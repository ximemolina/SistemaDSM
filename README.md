# SistemaDSM

Memoria compartida distribuida con paginación bajo demanda y coherencia MSI, en espacio de usuario sobre Linux.

- **Curso:** IC-6600 Principios de Sistemas Operativos
- **Autoras:** Ximena Molina y Susana Feng
- **Lenguaje:** C
- **Plataforma:** Linux x86-64

---

## 1. Qué es

Varios nodos, en distintas computadoras, aportan cada uno un bloque de memoria y el sistema los presenta como **una sola memoria compartida**. Las aplicaciones usan punteros normales; cuando tocan una página que no tienen, el `SIGSEGV` se intercepta, la página llega por TCP y la instrucción se reintenta.

- Cada nodo reserva el espacio global con `mmap` en la misma dirección base y protege con `PROT_NONE` lo que no tiene.
- El protocolo **MSI** (*Modified, Shared, Invalid*) evita que un nodo lea datos viejos.
- **Administración distribuida, sin coordinador central:** el home de cada página y el coordinador de cada barrera, lock y nombre de asignación se eligen por hash entre todos los nodos.
- **Asignación global descentralizada:** cada nodo administra las páginas de su propio rango, la tabla de asignaciones está replicada en todos y cada reserva se anuncia por broadcast. Una reserva se atiende primero en la memoria del nodo que la pide y, si no cabe, se completa con memoria de otros nodos.
- Membresía con `JOIN` / `NODE_LIST` y heartbeat UDP para detectar caídas.
- **Extra 1:** ejecución distribuida de tareas (`dsm_spawn` / `dsm_wait`) con reintento si cae un nodo.

---

## 2. Compilar

En **cada máquina**, desde la raíz del repositorio:

```sh
chmod +x run_suite.sh lab.sh
rm -rf build && make
```

Requisitos: Linux x86-64 con kernel ≥ 4.17, glibc ≥ 2.27, `gcc` y `make`.

---

## 3. Configuración

Todos los nodos usan **el mismo** archivo `.conf`. El nodo propio se elige con la variable `DSM_NODE_ID`.

| Archivo | Nodos | Uso en la demo |
|---|---|---|
| `dsm.conf` | 2 (uno por máquina) | Demo interactiva, `test_basic` y aplicaciones |
| `dsm4.conf` | 4 (dos por máquina) | Batería de pruebas |
| `dsm16.conf` | 16 (ocho por máquina) | Prueba de escala |
| `dsm.late.conf` | 2 (uno por máquina) | Unión tardía de un nodo  |
| `dsm.big.conf` | 2 (uno por máquina) | Aplicaciones con más memoria |

Parámetros principales:

| Parámetro | Significado | Valor |
|---|---|---|
| `page_size` | Tamaño de página | 4096 |
| `mem_per_node` | Memoria que aporta cada nodo (`K`/`M`/`G`) | 16M |
| `max_nodes` | Cantidad de nodos; debe coincidir con las líneas `node =` | 2 |
| `global_base_addr` | Dirección base común | `0x700000000000` |
| `request_timeout_ms` | Espera máxima por una página | 5000 |
| `barrier_timeout_ms` | Espera máxima en barreras y locks | 60000 |
| `heartbeat_port_offset` | Puerto UDP del heartbeat = puerto TCP + offset | 10 |
| `node = <id> <ip> <puerto>` | Un nodo del clúster | — |

Los puertos de esta pareja están en el rango **27800–27899**. La lista completa de parámetros y sus valores por defecto está en `src/config.c`.

---

## 4. Preparar las dos máquinas

En esta guía, **M0** es la máquina del nodo 0 y **M1** la del nodo 1.

**4.1. Obtener la IP de cada máquina:**

```sh
hostname -I
```

**4.2. Escribir las IP en la configuración** (el mismo cambio en ambas máquinas):

- `dsm.conf`: el nodo 0 con la IP de M0 y el nodo 1 con la de M1.
- `dsm4.conf`: los nodos 0 y 1 con la IP de M0, y los nodos 2 y 3 con la de M1.
- `dsm16.conf`: los nodos 0 a 7 con la IP de M0, y los nodos 8 a 15 con la de M1.


**4.3. Verificar el canal UDP del heartbeat:**

```sh
bash lab.sh udp-recv     # en M1
bash lab.sh udp-send     # en M0, mientras M1 escucha
```

M1 debe mostrar 5 líneas `RECIBIDO de ...`. Si no llegan, los nodos se unirán pero luego se marcarán como caídos.

---

## 5. Demo interactiva: coherencia en vivo

Muestra paso a paso el protocolo MSI, la asignación global, los locks y las barreras entre las dos máquinas.

**Arranque:**

```sh
pkill -f build/                                  # en ambas máquinas
DSM_NODE_ID=0 ./build/dsm_node dsm.conf          # en M0
DSM_NODE_ID=1 ./build/dsm_node dsm.conf          # en M1
```

Ambos deben mostrar `nodo X listo`. Luego, en orden:

| # | Máquina | Comando | Resultado esperado | Qué demuestra |
|---|---|---|---|---|
| 1 | M0 | `alloc 8192 demo` | `0x700000000000 (err 0)` | Reserva de 2 páginas en el espacio global |
| 2 | M1 | `alloc 8192 demo` | La misma dirección | Asignación con nombre: mismo puntero en todos los nodos |
| 3 | M1 | `allocs` | `demo`, 8192 bytes | La tabla de asignaciones está replicada |
| 4 | M0 | `write 0x700000000000 42` | `ok` | Fallo de escritura: la página llega en **M** |
| 5 | M0 | `local` | Página 0 en **M** | Estado local tras escribir |
| 6 | M1 | `read 0x700000000000` | `42` | Fallo de lectura: la página viaja por la red |
| 7 | M0 | `local` | Página 0 en **S** | M→S: el dueño baja a lectura compartida |
| 8 | M1 | `write 0x700000000000 99` | `ok` | Escritura sobre una página compartida |
| 9 | M0 | `local` | Página 0 ya no aparece (**I**) | La copia de M0 fue invalidada |
| 10 | M0 | `read 0x700000000000` | `99` | M0 nunca lee el dato viejo |
| 11 | M0 | `write 0x700000001000 7` | `ok` | Segunda página |
| 12 | M1 | `read 0x700000001000` | `7` | |
| 13 | M0 | `global` | Ambas páginas con home, dueño y copyset | Directorio distribuido de todo el sistema |
| 14 | M0 | `stats` | `invalidaciones` ≥ 1 en ambos nodos | Contadores del protocolo de todos los nodos |
| 15 | M0 | `lock 1` | `lock -> 0` | Obtiene el lock distribuido |
| 16 | M1 | `lock 1` | **Se queda esperando** | Exclusión mutua |
| 17 | M0 | `unlock 1` | M1 muestra `lock -> 0` | El lock pasa al otro nodo |
| 18 | M1 | `unlock 1` | `unlock -> 0` | |
| 19 | M0 | `barrier 5 2` | **Se queda esperando** | Barrera de 2 participantes |
| 20 | M1 | `barrier 5 2` | Ambos muestran `barrier -> 0` | Ambos continúan juntos |
| 21 | M0 | `write DIR 42` | Mensaje de error, el nodo sigue vivo | Validación de direcciones |
| 22 | M0 | `html` | `dsm_nodo0.html -> ok` | Reporte HTML desde M0 |
| 23 | M1 | `html` | `dsm_nodo1.html -> ok` | Reporte HTML desde M1 |
| 24 | M0 | `quit` | | Cierre con write-back |
| 25 | M1 | `quit` | | Cierre con write-back |

Para ver los reportes: `xdg-open dsm_nodo0.html` en M0 y `xdg-open dsm_nodo1.html` en M1. Cada uno incluye nodos, estadísticas de todos los nodos, asignaciones, tabla de páginas local y directorio global.

Otros comandos: `local [n]` y `global [n]` limitan la cantidad de filas; `html <archivo>` cambia el nombre del reporte.

---

## 6. Batería de pruebas (`run_suite.sh`)

`run_suite.sh` lanza en cada máquina los nodos indicados, guarda un log por nodo en `build/suite/<test>_n<id>.log` e imprime `PASS` o `FALLO` por nodo. Al final muestra `SUITE: TODO PASS` si todo pasó. Un `rc=124` significa timeout; el detalle está en el log.

Se ejecuta **el mismo comando casi a la vez** en ambas máquinas, cada una con sus ids. Antes de cada corrida: `pkill -f build/` en ambas.

### 6.1. Prueba básica (2 nodos)

```sh
./run_suite.sh dsm.conf "0" test_basic     # en M0
./run_suite.sh dsm.conf "1" test_basic     # en M1
```

**`test_basic`.** Prueba de extremo a extremo entre los dos nodos: ping-pong de 100 lecturas y escrituras alternadas (A), páginas aportadas por cada nodo escritas y leídas por el otro (D) y dos hilos por nodo incrementando 1000 veces palabras distintas de la misma página, para provocar *false sharing* (B). Esperado: `Test A/D/B ... OK` y `RESULTADO: PASS`.

### 6.2. Pruebas del sistema (4 nodos)

```sh
./run_suite.sh dsm4.conf "0 1" test_msi test_locks test_alloc test_edge     # en M0
./run_suite.sh dsm4.conf "2 3" test_msi test_locks test_alloc test_edge     # en M1
```

**`test_msi`: coherencia.** Recorre todas las transiciones del protocolo: varios lectores `I→S` (F1), escritor rotativo con invalidación durante 60 rondas (F2), upgrade `S→M` (F3), `M→S→M` (F4), un anillo de 100 pasos que detecta **lecturas desactualizadas** (F5), *false sharing* (F6), un acceso que cruza el límite de página (F7) y que los contadores de fallos, invalidaciones y fetch sean mayores que 0 (F8). Esperado: `F1…F8 OK`.

**`test_locks`: exclusión mutua.** Un contador compartido incrementado 300 veces por nodo bajo lock debe dar el total exacto (L1); la invariante `a == b` se verifica dentro de la sección crítica y falla si el lock no entrega el dato más reciente (L2); dos locks independientes protegen regiones distintas sin bloquearse entre sí (L3). Esperado: `L1…L3 OK`.

**`test_alloc`: asignador global.** `dsm_alloc_named` devuelve la misma dirección en todos los nodos (A1); nombres distintos no se solapan (A2); reservas concurrentes no producen bloques pisados (A3); una reserva imposible devuelve `NULL` sin colgarse (A4); la tabla de asignaciones está replicada (A5); `dsm_free` reutiliza el espacio y detecta la doble liberación (A6). Esperado: `A1…A6 OK`.

**`test_edge`: casos límite del manejador de fallos.** Un acceso a `NULL` en un proceso hijo termina con un `SIGSEGV` normal, porque el manejador solo atiende direcciones del espacio DSM (E1); `read()` del kernel sobre un buffer DSM funciona cuando la página está residente (E2). Esperado: `E1, E2 OK`.

### 6.3. Ejecución distribuida de tareas (4 nodos, por separado)

`test_task` se ejecuta sola, en una corrida aparte de la batería:

```sh
pkill -f build/                                      # en ambas máquinas
./run_suite.sh dsm4.conf "0 1" test_task             # en M0
./run_suite.sh dsm4.conf "2 3" test_task             # en M1
```

Dura más de 60 s, porque los nodos que se caen a propósito esperan antes de salir.

**`test_task`: Extra 1.** El nodo 0 lanza tareas a nodos específicos y a cualquier nodo; verifica el error ante una función inexistente, el balanceo de 30 tareas, datos de entrada y salida en el espacio DSM y tareas anidadas. Luego un nodo se cae a propósito: con `DSM_TASK_RETRY` la tarea se reintenta en otro nodo, sin reintento devuelve `DSM_ERR_NODE_DOWN`, y los siguientes envíos evitan al nodo caído. Esperado: `PASS` en todos los nodos.

### 6.4. Estabilidad 

Repite las pruebas de coherencia y locks 30 veces para descartar fallos intermitentes:

```sh
for i in $(seq 30); do ./run_suite.sh dsm4.conf "0 1" test_msi test_locks || break; done   # en M0
for i in $(seq 30); do ./run_suite.sh dsm4.conf "2 3" test_msi test_locks || break; done   # en M1
```

### 6.5. Escala (16 nodos)

Ejecuta la prueba de coherencia y PageRank con el máximo de nodos que admite el sistema, ocho por máquina:

```sh
./run_suite.sh dsm16.conf "0 1 2 3 4 5 6 7" test_msi app_pagerank          # en M0
./run_suite.sh dsm16.conf "8 9 10 11 12 13 14 15" test_msi app_pagerank    # en M1
```

**Qué evalúa.** Que el protocolo MSI, el directorio repartido por hash y las barreras sigan funcionando con 16 nodos: `test_msi` recorre todas las transiciones con muchos más lectores y escritores, y PageRank reparte el grafo en 16 partes que se leen entre sí. Esperado: `PASS` en los 16 nodos. Si hay timeouts de barrera, suba `barrier_timeout_ms` y revise `worker_pool_size` en `dsm16.conf`.

### 6.6. Unión tardía de un nodo

Por defecto, `dsm_init` espera a todos los nodos del `.conf` (`wait_all_nodes = 1`). Con `wait_all_nodes = 0`, un nodo previsto en la configuración puede arrancar más tarde, o caerse y volver a entrar: envía `JOIN`, los demás lo marcan vivo, copia la tabla de asignaciones de sus pares (`alloc_sync`) y su rango de memoria queda disponible.

**Generar la configuración** (en ambas máquinas; la última línea sustituye al valor por defecto):

```sh
{ cat dsm.conf; echo "wait_all_nodes = 0"; } > dsm.late.conf
md5sum dsm.late.conf     # debe coincidir en M0 y M1
```

**Secuencia:**

| # | Máquina | Acción | Resultado esperado |
|---|---|---|---|
| 1 | M0 | `DSM_NODE_ID=0 ./build/dsm_node dsm.late.conf` | `nodo 0 listo` sin esperar a M1 |
| 2 | M0 | `stats` | La columna del nodo 1 dice `caido` |
| 3 | M1 | `DSM_NODE_ID=1 ./build/dsm_node dsm.late.conf` | `nodo 1 listo` |
| 4 | M0 | `stats` (unos segundos después) | La columna del nodo 1 ya muestra sus contadores |
| 5 | M0 | `html` | En `dsm_nodo0.html`, el nodo 1 aparece como `vivo` |
| 6 | M0 | `alloc 8192 demo` y `write 0x700000000000 42` | Funciona normalmente |
| 7 | M1 | `alloc 8192 demo` y `read 0x700000000000` | Misma dirección y `42` |


---

## 7. Aplicaciones

Cada aplicación se ejecuta por separado, con un nodo en cada máquina. Ambos nodos corren el mismo programa con los mismos argumentos; la salida se ve en vivo en cada terminal. `dsm_init` espera hasta 30 s a que aparezca el otro nodo.

Antes de cada aplicación: `pkill -f build/` en ambas máquinas.

### 7.1. Multiplicación de matrices por tareas: `app_tasks`

```sh
DSM_NODE_ID=0 ./build/app_tasks dsm.conf 96     # en M0
DSM_NODE_ID=1 ./build/app_tasks dsm.conf 96     # en M1
```

Argumento: `N`, tamaño de las matrices (N × N).

Las matrices viven en el espacio DSM y la multiplicación se reparte en tareas que se ejecutan en ambos nodos con `dsm_spawn`. Al final, el resultado distribuido se compara con la multiplicación secuencial. Esperado: `app_tasks N=96 ... PASS`.

### 7.2. PageRank distribuido: `app_pagerank`

```sh
DSM_NODE_ID=0 ./build/app_pagerank dsm.conf 131072 16 12     # en M0
DSM_NODE_ID=1 ./build/app_pagerank dsm.conf 131072 16 12     # en M1
```

Argumentos:

- `N` = 131072: vértices del grafo. Se redondea hacia arriba para alinear el reparto a páginas; el valor real aparece como `N=` en la salida.
- `DEG` = 16: aristas que llegan a cada vértice.
- `ITER` = 12: máximo de iteraciones; se detiene antes si converge.

El grafo se guarda en formato CSR en el espacio DSM y cada nodo calcula el rango de su mitad de vértices leyendo los rangos del otro nodo. En cada iteración se acumula el cambio total con un lock y se sincroniza con barreras. El nodo 0 imprime `iter=` y `L1=` por iteración. Verifica que la suma de los rangos sea 1.0 y que la estructura del grafo esté intacta. Esperado: `RESULTADO: PASS` en ambos nodos.

Memoria aproximada: `N × (4 × DEG + 20)` bytes, unos 11 MB con estos valores.

### 7.3. Difusión de calor 3D: `app_heat3d`

```sh
DSM_NODE_ID=0 ./build/app_heat3d dsm.conf 2048 8     # en M0
DSM_NODE_ID=1 ./build/app_heat3d dsm.conf 2048 8     # en M1
```

Argumentos:

- `NZ` = 2048: planos del volumen en el eje Z. Cada plano ocupa exactamente una página.
- `STEPS` = 8: pasos de tiempo de la simulación.

Un volumen con un punto caliente en el centro se reparte por bloques de planos entre los nodos. En cada paso, cada nodo calcula sus planos y lee los planos frontera del otro nodo a través del DSM. El nodo 0 muestra en cada paso un mapa de calor a color del corte central. Verifica que los bordes no cambien, que no haya valores inválidos y que el calor se haya difundido. Esperado: `Simulacion: CORRECTA` y `RESULTADO: PASS`.

Memoria aproximada: `2 × NZ × 4 KB`, unos 16 MB con estos valores.

### 7.4. Cualquier nodo como maestro

En cada aplicación, un nodo hace de **maestro**: en `app_tasks` reparte las tareas; en PageRank y Heat-3D decide la convergencia, muestra el mapa de calor, verifica el resultado e imprime el resumen global. Por defecto es el nodo 0, pero el DSM no depende de eso: la variable `DSM_MASTER` lo cambia. Debe tener **el mismo valor en ambas máquinas**.

```sh
DSM_MASTER=1 DSM_NODE_ID=0 ./build/app_tasks dsm.conf 96     # en M0
DSM_MASTER=1 DSM_NODE_ID=1 ./build/app_tasks dsm.conf 96     # en M1
```

Ahora es **M1** quien reserva las matrices, reparte las tareas y verifica el resultado, mientras M0 solo ejecuta tareas. Cada nodo indica su papel al inicio (`maestro=n1`). Lo mismo funciona con `app_pagerank` y `app_heat3d`: con `DSM_MASTER=1`, el mapa de calor y la verificación aparecen en la terminal de M1.

---

## 8. Aplicaciones con más memoria

**8.1. Generar la configuración grande** (en ambas máquinas, después de escribir las IP en `dsm.conf`):

```sh
sed -e 's/^mem_per_node.*/mem_per_node = 256M/' \
    -e 's/^barrier_timeout_ms.*/barrier_timeout_ms = 300000/' \
    dsm.conf > dsm.big.conf
md5sum dsm.big.conf     # debe coincidir en M0 y M1
```

Cada nodo aporta 256 MB, para un total de **512 MB** de memoria compartida. El timeout de barrera se amplía porque las fases de inicialización tardan más.

**8.2. `app_tasks` con matrices grandes:**

```sh
DSM_NODE_ID=0 ./build/app_tasks dsm.big.conf 512     # en M0
DSM_NODE_ID=1 ./build/app_tasks dsm.big.conf 512     # en M1
```

Tres matrices de 512 × 512. El costo crece con N³, así que el límite aquí es el tiempo de cómputo más que la memoria.

**8.3. `app_pagerank` con 4 millones de vértices (~340 MB):**

```sh
DSM_NODE_ID=0 ./build/app_pagerank dsm.big.conf 4000000 16 12     # en M0
DSM_NODE_ID=1 ./build/app_pagerank dsm.big.conf 4000000 16 12     # en M1
```

**8.4. `app_heat3d` con 20 000 planos (~156 MB):**

```sh
DSM_NODE_ID=0 ./build/app_heat3d dsm.big.conf 20000 8     # en M0
DSM_NODE_ID=1 ./build/app_heat3d dsm.big.conf 20000 8     # en M1
```

Cada aplicación imprime al inicio la memoria que usa (`memoria=... MiB`) y al final las estadísticas por nodo: páginas recibidas, fallos, mensajes y bytes enviados muestran cuánta memoria se movió entre las máquinas. Estas corridas pueden tardar varios minutos. Si aparece `dsm_alloc fallo`, reduzcan `N` o `NZ`.


---

## 9. API

Declarada en `src/internal.h`:

```c
dsm_register_task(1, mi_funcion);                /* Extra 1: antes de dsm_init */
dsm_init("dsm.conf");

double *a = dsm_alloc_named("A", n * 8);         /* misma dirección en todos los nodos */
void   *p = dsm_alloc(4096);
dsm_prefetch_write(a, n * 8);                    /* pide las páginas en M de una vez */
a[0] = 1.0;                                      /* el DSM trae la página si hace falta */

dsm_barrier(1, num_nodos);
dsm_lock(7);  /* sección crítica */  dsm_unlock(7);

dsm_stats_t s;  dsm_stats(&s);                   /* dsm_stats_node(n, &s) para otro nodo */
dsm_write_html("reporte.html");

dsm_task_t t;  int64_t r;
dsm_spawn(1, &args, sizeof args, DSM_ANY_NODE, DSM_TASK_RETRY, &t);
dsm_wait(t, &r);

dsm_free(p);
dsm_shutdown();                                  /* write-back y cierre */
```

Errores: `DSM_ERR_NOMEM`, `DSM_ERR_TIMEOUT`, `DSM_ERR_NODE_DOWN`, `DSM_ERR_BAD_ARG`, `DSM_ERR_PROTO`, `DSM_ERR_IO`. La documentación completa está en el informe técnico.

---

## 10. Estructura

| Archivo | Responsabilidad |
|---|---|
| `src/internal.h` | API pública, tipos, formato de los mensajes y contrato entre módulos (reglas de hilos y locks) |
| `src/config.c` | Lectura y validación del `.conf` |
| `src/cluster.c` | Membresía, heartbeat UDP, hash del home y de los coordinadores |
| `src/network.c` | Sockets TCP, hilo listener, pools de hilos, mensajes y RPC |
| `src/pager.c` | `mmap`, doble mapeo, manejador de `SIGSEGV`, `mprotect`, estados MSI locales |
| `src/directory.c` | Directorio en el home, fetch, invalidaciones, write-back |
| `src/alloc.c` | Asignación global descentralizada: rango propio de cada nodo, tabla replicada y home de cada nombre por hash |
| `src/dsm.c` | API pública, barreras y locks |
| `src/stats.c` | Estadísticas, tablas de páginas y reporte HTML |
| `src/tasks.c` | Ejecución distribuida de tareas (Extra 1) |
| `src/main.c` | Nodo interactivo `dsm_node` |
| `apps/` | Pruebas y aplicaciones (`app_*`) |
| `run_suite.sh`, `lab.sh` | Preparación del laboratorio y ejecución de pruebas |

---

## 11. Limitaciones conocidas

- **Membresía definida en la configuración.** Un nodo previsto en el `.conf` puede unirse tarde o volver a unirse tras una caída, pero no se puede agregar un nodo nuevo sin reiniciar: el espacio global (`max_nodes × mem_per_node`), las direcciones y el hash del home dependen de la lista de nodos. Además, mientras un nodo previsto no haya entrado, las páginas cuyo home es ese nodo no están disponibles.
- **Sin tolerancia a fallos (Extra 2).** Las caídas se detectan y las operaciones afectadas fallan con `DSM_ERR_NODE_DOWN`, pero los datos de un nodo caído con páginas en estado M se pierden.

---

## 12. Problemas frecuentes

| Síntoma | Solución |
|---|---|
| `dsm_init` termina con `DSM_ERR_TIMEOUT` | Falta un nodo, la IP no coincide con su línea `node =` o los `.conf` difieren entre máquinas. |
| Los nodos se unen y luego se marcan como caídos | El heartbeat UDP no llega: verifique con `lab.sh udp-send` / `udp-recv`. |
| `bind/listen` o `heartbeat bind` falla | Quedó un proceso anterior: `pkill -f build/` en ambas máquinas. |
| `rc=124` en `run_suite.sh` | Timeout: revise `build/suite/<test>_n<id>.log`. |
| `Permission denied` (código 126) | `rm -rf build && make`. |
| `dsm_alloc fallo` | La aplicación pide más memoria que la configurada: reduzca los argumentos o use `dsm.big.conf`. |
| Falla `mmap` con `MAP_FIXED_NOREPLACE` | Dirección base ocupada: cambie `global_base_addr` en **todos** los `.conf`. |