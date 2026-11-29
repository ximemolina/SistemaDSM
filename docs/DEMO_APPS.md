# Aplicaciones de gran memoria sobre el DSM

Este documento cubre el entregable de aplicaciones: dos programas diferentes e independientes, adaptados al API del DSM del proyecto, con escenarios de memoria, métricas, rendimiento y guía de demo. Los comandos de ejecución coinciden con el `README.md`.


## 1. Investigación

Los dos kernels elegidos son representativos de cargas donde el cuello de botella es la memoria y no la CPU:

- **SpMV / PageRank.** Williams et al. (*Auto-tuning Memory Intensive Kernels for Multicore*, PERI) analizan SpMV como un kernel con intensidad aritmética muy baja: pocas operaciones por cada `double` e índice leídos de memoria (<https://www.davidhbailey.com/dhbpapers/scidac08_peri-a.pdf>). La encuesta de Xiao et al. (ACM Computing Surveys, 2023) explica que los accesos irregulares y el tamaño de la matriz impiden aprovechar la caché (<https://dl.acm.org/doi/10.1145/3604606>).
- **Stencils 3D.** El mismo informe PERI describe la ecuación del calor 3D como otro kernel limitado por memoria: cada barrido recorre dos arreglos completos con pocas operaciones por punto.

Implementaciones localizadas y adaptadas:

1. **PageRank CSR:** `step2.c` y `step3.c` de <https://github.com/purtroppo/PageRank> (versión CSR secuencial y versión OpenMP) y <https://github.com/louridas/pagerank> (diseño para millones de vértices con matriz dispersa). Se conservó la representación CSR transpuesta y el método de potencias; OpenMP se sustituyó por partición de filas entre nodos DSM.
2. **Heat-3D:** `heat-3d.c` de PolyBench/C (<https://github.com/Meinersbur/polybench/blob/master/polybench-code/stencils/heat-3d/heat-3d.c>) y `stencil/3dHeat/heat.c` (<https://github.com/SumedhArani/Parallel-Computing/blob/master/stencil/3dHeat/heat.c>). El intercambio de halo con MPI se sustituyó por páginas compartidas con coherencia MSI, siguiendo la descomposición por planos de <https://github.com/vinayakbhosle001/Parallel-3D-Stencil-Computation-using-MPI>.

## 2. Adaptación al API DSM

| Mecanismo de la implementación original | Reemplazo en este proyecto |
|---|---|
| `malloc` / `new[]` / `mmap` de matrices y vectores | `dsm_alloc_named` (`pr_rowptr`, `pr_src`, `pr_rank`, `pr_next`, `heat_cur`, `heat_nxt`, más un bloque de control por app). Todos los nodos piden el mismo nombre y reciben el mismo puntero. |
| Inicialización secuencial | Inicialización cooperativa: cada nodo llena su rango de filas (PageRank) o los planos `z % nodos == id` (Heat-3D). |
| `#pragma omp parallel for` | Reparto estático de filas o planos alineados a página; un hilo de aplicación por nodo. |
| `atomic` sobre `p_next[dst]` (modelo push) | Modelo **pull** con CSR transpuesto: cada nodo escribe solo las filas que le corresponden. |
| `reduction(+:sum)` de OpenMP / MPI | Acumulador en memoria DSM protegido con `dsm_lock`/`dsm_unlock`. |
| `barrier` de OpenMP / `MPI_Barrier` | `dsm_barrier(id, n)`, con ids distintos por iteración. |
| `MPI_Isend`/`MPI_Irecv` del halo | No hay copia de halo: el nodo lee los planos vecinos directamente; el `SIGSEGV` trae la página y MSI mantiene la coherencia. |
| `MPI_Allreduce` del residuo | `delta_acc` en DSM con lock y barrera; el nodo 0 decide la convergencia y la publica en `conv`. |
| Intercambio `p_curr` ↔ `p_next` | Intercambio de punteros locales; los arreglos siguen en el DSM. |

Para evitar *false sharing*, los rangos escritos por nodos distintos empiezan en límites de página: PageRank alinea `N` a `1024 × nodos` entradas (múltiplo común de 512 `double` y 1024 `uint32_t` por página) y en Heat-3D un plano ocupa exactamente una página. Las variables de control usan páginas aparte de los datos.

## 3. Aplicación 1: PageRank distribuido

- **Grafo:** regular y determinista. Para cada destino `d`, sus `DEG` enlaces entrantes son `(d + k·N/DEG) mod N`, con `k = 0..DEG-1`. Cada vértice tiene exactamente `DEG` salidas, por lo que no hace falta un arreglo de grados y la suma de los rangos se conserva.
- **Iteración:** `next[d] = (1 − 0.85)·pref(d) + 0.85 · Σ rank[src] / DEG`, con `pref(d) = ((d mod 97) + 1) / (49 · Σpref)`, normalizado para que `Σpref = 1`.
- **Partición:** `rows_per_node = N / nodos` y `d0 = id · rows_per_node`. Cada nodo escribe `rowptr`, `src`, `rank` y `next` solo en su rango, y lee los rangos de todo el grafo.
- **Sincronización por iteración:** reinicio de acumuladores → barrera → cálculo local → suma con lock → barrera → el nodo 0 evalúa L1 y publica `conv` → barrera → intercambio de buffers.
- **Verificación:** suma global de los rangos igual a 1 (tolerancia 1e-6), estructura CSR correcta en una muestra y L1 decreciente.
- **Memoria:** `(N+1)·4 + N·DEG·4 + 2·N·8 + 2·page_size` bytes, aproximadamente `N · (4·DEG + 20)`.
- **Salida:** `iter=` y `L1=` por iteración, línea `tiempos:`, estadísticas por nodo, `suma=` y `RESULTADO`. Cada nodo escribe `reporte_pagerank_nodo<ID>.html`.
- **Uso:** `app_pagerank <conf> [N] [DEG] [ITER]`, por defecto `131072 16 12`.

## 4. Aplicación 2: ecuación del calor 3D

- **Dominio:** `NX × NY × NZ`, con `NY = 8` y `NX = page_size / (NY · 8) = 64`, de modo que **un plano Z ocupa exactamente una página**.
- **Esquema:** stencil de 7 puntos de PolyBench, `T' = T + 0.125 · (Σ vecinos − 6T)`, con fronteras de Dirichlet.
- **Condición inicial:** un campo base lineal `T(x,y,z) = 20 + 0.01x + 0.02y + 0.03z`, cuyo laplaciano discreto es cero (el esquema lo deja invariante), más un **punto caliente** de +100 en el centro del volumen. Durante la simulación el calor se difunde desde ese punto hacia los planos vecinos, incluidos los que pertenecen al otro nodo.
- **Partición:** los planos `1..NZ−2` se reparten en bloques contiguos por nodo; los planos `0` y `NZ−1` quedan fijos.
- **Sincronización por paso:** reinicio de la suma → barrera → stencil sobre `cur` escribiendo en `nxt` → suma con lock → barrera → impresión → intercambio.
- **Visualización:** el nodo 0 imprime en cada paso un mapa de calor a color del corte central XY. Con la variable `DSM_QUIET` se desactiva para medir tiempos.
- **Verificación:**
  - **Límites:** los bordes X/Y conservan el valor del campo base (error < 1e-9).
  - **Valores válidos:** ningún `NaN` ni infinito.
  - **Difusión:** el aumento máximo de temperatura respecto al campo base es mayor que 1e-9, es decir, el calor efectivamente se propagó.
- **Memoria:** `2 · NZ · page_size + 2 · page_size` bytes.
- **Salida:** `step=` y `suma=` por paso, mapa de calor, línea `tiempos:`, bloque `VERIFICACION` con `Limites:`, `Difusion:` y `Simulacion:`, estadísticas por nodo y `RESULTADO`. Cada nodo escribe `reporte_heat3d_nodo<ID>.html`.
- **Uso:** `app_heat3d <conf> [NZ] [STEPS]`, por defecto `2048 8`.

## 5. Escenarios y distribución de memoria

| Escenario | Configuración | PageRank | Heat-3D | Memoria del clúster |
|---|---|---|---|---|
| A. Demo estándar | `dsm.conf`: 2 nodos × 16 MiB | N = 131 072, DEG = 16 → **10.51 MiB** (rowptr 0.50, src 8.00, vectores 2.00) | NZ = 2048 → **16.01 MiB** (dos buffers de 8.00 MiB) | 32 MiB |
| B. Cuatro nodos | `dsm4.conf`: 4 nodos × 16 MiB (2 por máquina) | Igual que A | Igual que A | 64 MiB |
| C. Memoria amplia | `dsm.big.conf`: 2 nodos × 256 MiB | N = 4 000 000 → 4 001 792 tras alinear → **~320.6 MiB**, 64 M aristas | NZ = 40 000 → **~312.5 MiB** | 512 MiB |

En el escenario C, las aplicaciones ocupan más del 60 % de la memoria total del clúster, por lo que sus datos necesariamente quedan repartidos entre ambas máquinas.

El asignador global busca primero un hueco en el rango del nodo que hace la reserva y, si no cabe, lo completa con memoria de otros nodos. En una reserva con nombre, el primer nodo que la pide determina dónde queda; por eso, en la práctica, muchas páginas de datos quedan en el rango de un solo nodo y los demás las acceden de forma remota. Esto es justamente lo que ejercita el DSM: el tráfico de páginas entre máquinas. En el escenario C, las reservas no caben en el rango de un nodo y se reparten entre ambos.

## 6. Datos de prueba, estadísticas y rendimiento

### 6.1. Pruebas de desarrollo (una sola máquina)

Durante el desarrollo, ambas aplicaciones se probaron en una sola máquina (WSL2 Ubuntu, x86-64, gcc 15.2, `-O2 -pthread`, página de 4096 B) con nodos en `127.0.0.1`. Estas corridas validaron la lógica, pero **no son la evidencia de la entrega**: el tráfico pasa por el loopback y no por la red. Además, se hicieron con versiones anteriores del código:

- Heat-3D todavía no tenía el punto caliente; la verificación era el error contra el campo lineal.
- El contador de invalidaciones no incluía las que viajan dentro de un FETCH de escritura (ver §9, problema 8), por lo que el nodo 0 mostraba 0 invalidaciones.

Resumen de esas corridas, como referencia de órdenes de magnitud:

| Escenario de desarrollo | App | Páginas recibidas (n0 / n1) | Bytes TX (n0 / n1) | Tiempo total | Resultado |
|---|---|---|---|---|---|
| 2 nodos × 16 MiB | PageRank, N = 131 072 | 4 321 / 4 322 | 23.7 MB / 15.7 MB | 2.32 s | `suma=1.000000000`, PASS |
| 2 nodos × 16 MiB | Heat-3D, NZ = 2048 | 3 615 / 3 614 | 20.3 MB / 10.9 MB | 1.83 s | PASS |
| 2 nodos × 64 MiB | PageRank, N = 524 288 | 17 185 / 17 186 | 93.5 MB / 60.6 MB | 8.14 s | `suma=1.000000000`, PASS |
| 2 nodos × 64 MiB | Heat-3D, NZ = 8192 | 14 368 / 14 367 | 59.6 MB / 63.8 MB | 6.22 s | PASS |

### 6.2. Evidencia en el laboratorio (dos máquinas físicas)

Cada nodo imprime su IP (`ip=...`), la línea `tiempos:`, sus contadores (`stats_local`) y el resultado, que se comparte por DSM para que ambos nodos reporten lo mismo. Completar con los logs de cada corrida:

| Dato del log | PageRank M0 (n0) | PageRank M1 (n1) | Heat-3D M0 (n0) | Heat-3D M1 (n1) |
|---|---|---|---|---|
| `ip=` | | | | |
| `memoria=` (MiB) | | | | |
| `tiempos: init / calculo` (ms) | | | | |
| `tiempos: paginas_rx / fallos / bytes_tx` | | | | |
| `stats_local: faultR / faultW` | | | | |
| `stats_local: rx / inv / fetch` | | | | |
| `stats_local: txMsg / txBytes` | | | | |
| Verificación | `suma=` | | `Limites` / `Difusion` | |
| `RESULTADO` | | | | |

Repetir la tabla para el escenario C (memoria amplia).

Las IP distintas en las columnas M0 y M1 prueban que el espacio DSM cruzó la red: cuando un nodo lee una página cuyo dueño es el otro, `rx` crece en el lector y `fetch` en el dueño.

### 6.3. Escalabilidad: 1, 2 y 4 nodos

Se ejecuta **el mismo problema** (valores por defecto de cada app) con 1, 2 y 4 nodos, sin mapa de calor. La configuración `dsm1.conf` es una copia de `dsm.conf` con `max_nodes = 1`, `mem_per_node = 64M` y solo la línea del nodo 0.

```sh
# 1 nodo (solo M0)
DSM_QUIET=1 ./run_suite.sh dsm1.conf "0" app_pagerank app_heat3d

# 2 nodos
DSM_QUIET=1 ./run_suite.sh dsm.conf "0" app_pagerank app_heat3d       # en M0
DSM_QUIET=1 ./run_suite.sh dsm.conf "1" app_pagerank app_heat3d       # en M1

# 4 nodos
DSM_QUIET=1 ./run_suite.sh dsm4.conf "0 1" app_pagerank app_heat3d    # en M0
DSM_QUIET=1 ./run_suite.sh dsm4.conf "2 3" app_pagerank app_heat3d    # en M1

# Después de cada corrida
grep -h tiempos build/suite/app_*_n*.log
```

Se toma el tiempo de cálculo máximo entre los nodos. Speedup = T₁ / Tₙ.

| App | Nodos | Cálculo (ms) | Speedup | Páginas recibidas (total) | Bytes enviados (total) |
|---|---|---|---|---|---|
| PageRank | 1 | | 1.00 | | |
| PageRank | 2 | | | | |
| PageRank | 4 | | | | |
| Heat-3D | 1 | | 1.00 | | |
| Heat-3D | 2 | | | | |
| Heat-3D | 4 | | | | |

**Interpretación esperada.** El speedup depende de la relación entre cómputo y comunicación. En Heat-3D cada nodo solo intercambia los planos frontera con sus vecinos, así que la comunicación por paso es pequeña frente al cómputo. En PageRank cada nodo lee rangos de todo el grafo en cada iteración, y cada fallo de página cruza la red; es posible que con más nodos el tiempo aumente. Las columnas de páginas y bytes muestran ese costo de coherencia.

## 7. Ejecución en el laboratorio

### 7.1. Preparación

Seguir la sección 4 del `README.md`: escribir las IP en `dsm.conf` y `dsm4.conf`, verificar con `md5sum` que ambas máquinas tienen la misma configuración, comprobar el UDP del heartbeat con `lab.sh` y compilar en cada máquina con `rm -rf build && make` (los binarios generados en otra máquina pueden requerir otra versión de glibc).

Antes de cada aplicación: `pkill -f build/` en ambas máquinas.

### 7.2. PageRank en dos máquinas

```sh
DSM_NODE_ID=0 ./build/app_pagerank dsm.conf 131072 16 12     # en M0
DSM_NODE_ID=1 ./build/app_pagerank dsm.conf 131072 16 12     # en M1
```

Ambos nodos deben mostrar su IP, la línea `tiempos:`, sus estadísticas y `RESULTADO: PASS`; el nodo 0 imprime además `iter=`/`L1=` y `suma=1.000000000`.

### 7.3. Heat-3D en dos máquinas

```sh
DSM_NODE_ID=0 ./build/app_heat3d dsm.conf 2048 8     # en M0
DSM_NODE_ID=1 ./build/app_heat3d dsm.conf 2048 8     # en M1
```

El nodo 0 muestra el mapa de calor en cada paso y el bloque `VERIFICACION` con `Limites: OK`, `Difusion: OK` y `Simulacion: CORRECTA`. Ambos nodos deben terminar con `RESULTADO: PASS`.

### 7.4. Escenario de memoria amplia

Generar `dsm.big.conf` en ambas máquinas (256 MiB por nodo y `barrier_timeout_ms = 300000`), como indica la sección 8 del `README.md`, y ejecutar:

```sh
DSM_NODE_ID=0 ./build/app_pagerank dsm.big.conf 4000000 16 12     # en M0
DSM_NODE_ID=1 ./build/app_pagerank dsm.big.conf 4000000 16 12     # en M1

DSM_NODE_ID=0 ./build/app_heat3d dsm.big.conf 40000 8             # en M0
DSM_NODE_ID=1 ./build/app_heat3d dsm.big.conf 40000 8             # en M1
```

Estas corridas pueden tardar varios minutos. Si aparece `dsm_alloc fallo`, reducir `N` o `NZ`.


## 8. Problemas presentados y soluciones

1. **Normalización del vector de teletransporte.** La primera versión de PageRank usaba `pref(d) = w(d)/N`, y la suma de los rangos convergía a un valor distinto de 1 (`suma=0.999725600`). Se normalizó por `Σw` y la suma quedó exacta (`1.000000000`).
2. ***False sharing* en los límites de partición.** `rowptr` tiene entradas de 4 B y `rank` de 8 B; si el corte entre nodos cae dentro de una página, cada escritura invalida la del vecino. Se alineó `N` a `1024 × nodos` entradas, y en Heat-3D un plano mide exactamente una página.
3. **Contención en el modelo push.** La fórmula original de PageRank acumula sobre el destino (`p_next[d] += ...`), lo que concentra millones de escrituras en pocas páginas. Se cambió a CSR transpuesto con modelo pull: cada nodo escribe solo sus filas.
4. **Configuraciones mezcladas.** `dsm.conf` trae las IP del laboratorio; usarlo en una sola máquina provoca `DSM_ERR_TIMEOUT` en `dsm_init`. Para el desarrollo local se crearon configuraciones con `127.0.0.1`.
5. **Estadísticas al apagar.** Pedir `dsm_stats_node` después de que el otro nodo llamó a `dsm_shutdown` produce `stats no disponibles`. Las apps consultan las estadísticas y escriben su reporte HTML antes de la barrera final.
6. **Límite de memoria.** Con 16 MiB por nodo, el escenario de memoria amplia no cabe. Se creó `dsm.big.conf` con 256 MiB por nodo y un timeout de barrera mayor, porque las fases de inicialización tardan más.
7. **Leer memoria DSM después de `dsm_shutdown`.** Al compartir el resultado con un `failflag` en DSM, la primera versión lo leía después de apagar el pager: el nodo 1 terminaba con `DSM_ERR_TIMEOUT: la pagina no llego`. Se movió la lectura antes del shutdown y ahora ambos nodos imprimen el mismo resultado.
8. **Invalidaciones sin contar.** Con 2 nodos, la invalidación de la copia de la fuente viaja dentro del FETCH de escritura (ahorra un `INVALIDATE` y su `ACK`), pero el contador solo sumaba los `INVALIDATE` explícitos, así que el nodo 0 mostraba 0. Se agregó el conteo en `pager_on_fetch`.
9. **Verificación ambigua en Heat-3D.** Con la verificación original, si el calor no se difundía también se reportaba "Limites: FALLO". Se separaron las dos comprobaciones (`Limites` y `Difusion`) para que el mensaje indique exactamente qué falló.

## 9. Limitaciones conocidas

- La verificación de PageRank usa un grafo regular sintético. Permite comprobar un resultado exacto (la suma de rangos igual a 1) y escalar el tamaño a voluntad para estresar el DSM, pero no reproduce la distribución de grados de una red real.
- Heat-3D parte de un campo base manufacturado con un punto caliente: comprueba exactitud en los bordes y la propagación del calor, no un caso físico calibrado.
- No hay tolerancia a fallos (Extra 2): si un nodo muere con páginas en estado M, el resultado se pierde.
- Las aplicaciones usan un hilo de aplicación por nodo; el paralelismo dentro de cada nodo queda como trabajo futuro.