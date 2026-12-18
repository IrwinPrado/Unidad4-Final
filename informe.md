# Informe Final — Unidad IV: Desempeño, Optimización y Monitoreo de Bases de Datos

* **Alumno:** Irwin Gabriel Martinez Prado y Sergio de Jesus Coronel Beltran
* **Motores utilizados:** PostgreSQL 16 (Docker: `postgres-practica`) y MongoDB 7.0.43 (Docker: `mongo-practica`)
* **Bases de datos:** `bdventas` (PostgreSQL, 50,000 registros) y `BDventas` (MongoDB, 3 documentos iniciales)

---

## Laboratorio 4.1 · Diagnóstico inicial

* **Objetivo:** Medir la línea base de rendimiento, planes de ejecución, sesiones activas y uso de recursos en ambos motores.
* **PostgreSQL (`bdventas`):** Consulta `SELECT * FROM ventas WHERE idcliente = 101;` usando `EXPLAIN (ANALYZE, BUFFERS)`.
* **MongoDB (`BDventas`):** Consulta `db.ventas.find({idcliente: 101}).explain("executionStats");` y revisión de `opcounters`, `connections`, `mem` (157 MB resident / 586 MB virtual) y `db.stats()`.
* **Hipótesis de cuello de botella:**
  1. Falta de índice en `idcliente`, obligando a un escaneo completo (`Seq Scan` / `COLLSCAN`) en ambas bases.
  2. Posible saturación de lecturas/memoria conforme crezca el volumen de datos sin estrategias de proyección ni paginación.

---

## Laboratorio 4.2 · Optimización comparativa

### Tabla comparativa (Antes vs. Después)

| Motor | Prueba | Plan / Etapa | Tiempo | Filas / Docs examinados | Devueltos | Buffers / Tamaño |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **PostgreSQL 16** | **Antes:** `SELECT *` con `DATE(fecha_venta)` | `Seq Scan` | **19.267 ms** (plan: 2.222 ms) | 50,000 (49,939 descartadas) | 61 filas (width 36) | `shared hit=422` |
| **PostgreSQL 16** | **Después:** Rango de fechas + proyección (`id, idcliente, importe`) | `Seq Scan` | **6.333 ms** (plan: 0.737 ms) | 50,000 (49,939 descartadas) | 61 filas (width 15) | `shared hit=422` |
| **MongoDB 7.0.43** | **Antes:** `find({estado: "Pagada"})` | `COLLSCAN` | **0 ms** | 3 docs (`totalKeysExamined: 0`) | 2 docs | `size: 340 B` / `storageSize: 20,480 B` |
| **MongoDB 7.0.43** | **Después:** Con proyección `{idcliente: 1, importe: 1, _id: 0}` | `PROJECTION_SIMPLE` + `COLLSCAN` | **0 ms** | 3 docs (`totalKeysExamined: 0`) | 2 docs | `avgObjSize: 113 B` |

### Interpretación y conclusión
* **PostgreSQL:** Aunque ambos planes realizaron un `Seq Scan` leyendo los mismos **422 buffers** (aún sin índice en `fecha_venta`), al eliminar la función `DATE()` y limitar las columnas proyectadas (el ancho bajó de **36 bytes** a **15 bytes**), el tiempo de ejecución se redujo de **19.267 ms a 6.333 ms** (**~3 veces más rápido**). Además, la consulta por rango queda preparada para aprovechar un índice.
* **MongoDB:** Con solo 3 documentos, ambos `explain` responden en **0 ms** mediante `COLLSCAN`. La mejora se refleja en la etapa `PROJECTION_SIMPLE`, que evita enviar campos innecesarios (como `_id`) hacia la aplicación.

---

## Laboratorio 4.3 · Diseño y evaluación de índices

### Índices creados
* **PostgreSQL (`bdventas`):**
  * Índice simple: `idx_ventas_cliente` sobre `ventas(idcliente)`
  * Índice compuesto: `idx_ventas_estado_fecha` sobre `ventas(estado, fecha_venta)`
* **MongoDB (`BDventas`):**
  * Índice simple: `idcliente_1` (`{ idcliente: 1 }`)
  * Índice compuesto: `estado_1_fecha_venta_1` (`{ estado: 1, fecha_venta: 1 }`)

### Tabla comparativa (Sin índice vs. Con índice)

| Motor | Consulta | Plan / Etapa (Antes) | Tiempo / Docs (Antes) | Plan / Etapa (Después) | Tiempo / Docs (Después) | Mejora observada |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **PostgreSQL 16** | `idcliente = 101` | `Seq Scan` (referencia previa en Lab 4.1) | 422 buffers leídos (50,000 filas) | `Bitmap Heap Scan` + `Bitmap Index Scan` (`idx_ventas_cliente`) | **0.310 ms** (plan: 1.066 ms) / `shared hit=27 read=2` | Reducción drástica de buffers (de 422 a 29) y respuesta sub-milisegundo |
| **PostgreSQL 16** | `estado = 'Pagada' AND fecha_venta >= '2026-01-01'` | `Seq Scan` | **23.478 ms** (plan: 4.174 ms) / 50,000 filas (`shared hit=422`, 37,976 descartadas) | `Bitmap Heap Scan` + `Bitmap Index Scan` (`idx_ventas_estado_fecha`) | **3.351 ms** (plan: 0.145 ms) / 12,024 filas (`shared hit=422 read=13`) | **~7 veces más rápido** (de 23.478 ms a 3.351 ms) |
| **MongoDB 7.0.43** | `{estado: "Pagada", fecha_venta: {$gte: ISODate("2026-01-01")}}` | `COLLSCAN` | **0 ms** / 3 docs examinados (`totalKeysExamined: 0`) | `FETCH` + `IXSCAN` (`estado_1_fecha_venta_1`) | **1 ms** / 2 llaves y 2 docs examinados | **100% de eficiencia**: solo examinó los 2 documentos devueltos |

### Interpretación y conclusión
* **PostgreSQL:** El índice compuesto **`idx_ventas_estado_fecha`** eliminó el escaneo secuencial de las 50,000 filas y redujo el tiempo de ejecución de **23.478 ms a 3.351 ms** (~7× más rápido). Para `idcliente = 101`, el índice simple **`idx_ventas_cliente`** logró responder en **0.310 ms** leyendo únicamente **27 bloques de tabla + 2 del índice**.
* **MongoDB:** Con el índice compuesto **`estado_1_fecha_venta_1`**, el optimizador reemplazó `COLLSCAN` por `IXSCAN` + `FETCH`, logrando examinar exactamente las **2 llaves y 2 documentos** necesarios para devolver los **2 resultados**.

---

## Laboratorio 4.4 · Monitoreo de consultas lentas, estadísticas de índices y uso de memoria

### PostgreSQL (`bdventas`)

#### 1. Uso y tamaño de los índices (`pg_stat_user_indexes`)
| Índice | Veces usado (`idx_scan`) | Filas leídas (`idx_tup_read`) | Tamaño |
| :--- | :--- | :--- | :--- |
| `ventas_pkey` | 0 | 0 | 1,112 kB |
| `idx_ventas_cliente` | 1 | 28 | 392 kB |
| `idx_ventas_estado_fecha` | 1 | 12,024 | 392 kB |

#### 2. Tamaño de la tabla vs. índices y eficiencia de caché
* **Tamaño de la tabla (`ventas`):** `3,408 kB`
* **Tamaño total de índices:** `1,896 kB` (aproximadamente el 35.7% del tamaño total)
* **Tamaño total de la relación:** `5,304 kB`
* **Ratio de acierto en caché (`ratio_cache`):** `1.00000000000000000000` (**100%** de las lecturas se resolvieron desde memoria RAM sin requerir lecturas de disco).

---

### MongoDB (`BDventas`)

#### 1. Estadísticas de índices (`$indexStats`)
| Índice | Llave | Accesos (`ops`) | Monitoreado desde (`since`) |
| :--- | :--- | :--- | :--- |
| `_id_` | `{ _id: 1 }` | 0 | `2026-12-18T06:13:07.625Z` |
| `estado_1_fecha_venta_1` | `{ estado: 1, fecha_venta: 1 }` | 0 | `2026-12-18T06:37:35.706Z` |
| `idcliente_1` | `{ idcliente: 1 }` | 0 | `2026-12-18T06:37:35.687Z` |

*(Nota: Los contadores en `0` se deben a que las consultas de evaluación se ejecutaron con `explain()`, el cual no incrementa el contador de operaciones reales en `$indexStats`.)*

#### 2. Database Profiler
* Se activó temporalmente el perfilador en nivel 2 (`db.setProfilingLevel(2)`), se ejecutó `db.ventas.find({ estado: "Pagada" }).toArray()`, se consultó `db.system.profile` y posteriormente se desactivó (`db.setProfilingLevel(0)`), confirmando `{ was: 2, slowms: 100, sampleRate: 1, ok: 1 }`.

---

### Interpretación y conclusión
* **PostgreSQL:** La tabla `ventas` mantiene un **`ratio_cache` de 1.0 (100%)**, lo que indica un desempeño óptimo en memoria para el volumen actual de 50,000 registros. Los índices secundarios ocupan poco espacio (**392 kB** cada uno) y ya registran uso efectivo en `pg_stat_user_indexes`.
* **MongoDB:** La combinación de `$indexStats` y el `Database Profiler` (`slowms: 100`) permite auditar qué índices están recibiendo carga real y detectar consultas lentas sin impactar el rendimiento al desactivar el nivel 2 tras el diagnóstico.

### Evidencias
![Uso de índices en PostgreSQL](evidencias/lab44_pg_indices_uso.png)
![Tamaño de tabla y ratio de caché en PostgreSQL](evidencias/lab44_pg_tablas_tamano.png)
![Estadísticas de índices en MongoDB](evidencias/lab44_mongo_index_stats.png)
![Database Profiler en MongoDB](evidencias/lab44_mongo_profiler.png)

---

## Laboratorio 4.5 · Tuning y ajuste de parámetros del motor

### 1. Parámetros actuales en PostgreSQL 16 (`bdventas`)

| Parámetro | Valor actual (`setting`) | Unidad | Equivalencia / Descripción |
| :--- | :--- | :--- | :--- |
| `effective_cache_size` | `524288` | `8kB` | **4 GB** (estimación de caché total del SO + PostgreSQL para el planificador) |
| `maintenance_work_mem` | `65536` | `kB` | **64 MB** (memoria máxima para operaciones de mantenimiento como `VACUUM` o `CREATE INDEX`) |
| `max_connections` | `100` | — | Máximo de conexiones concurrentes permitidas |
| `random_page_cost` | `4` | — | Costo estimado de lectura aleatoria en disco (valor por defecto orientado a HDD) |
| `shared_buffers` | `16384` | `8kB` | **128 MB** (memoria compartida dedicada a buffers de PostgreSQL) |
| `work_mem` | `4096` | `kB` | **4 MB** (memoria máxima por operación de ordenamiento o hash) |

* **Ajuste temporal de sesión probado:** Se ejecutó `SET work_mem = '32MB';` para evaluar el comportamiento de la consulta de ordenamiento (`SELECT id, idcliente, importe, fecha_venta FROM ventas ORDER BY importe DESC LIMIT 5000;`), multiplicando por 8 la memoria disponible por sesión para operaciones `Sort` sin afectar el resto del servidor.

---

### 2. Parámetros actuales en MongoDB 7.0.43 (`BDventas`)

* **Caché de WiredTiger:**
  * **Máximo configurado (`maximum bytes configured`):** `3,259 MB` (~**3.18 GB**)
  * **En uso actualmente (`bytes currently in the cache`):** `0.104 MB` (menos del 0.01% de la caché asignada)
* **Límite de memoria para ordenamientos (`internalQueryMaxBlockingSortMemoryUsageBytes`):** `104,857,600` bytes (**100 MB**)
* **Conexiones (`serverStatus().connections`):**
  * Actuales (`current`): `6`
  * Disponibles (`available`): `96,531`
  * Creadas en total (`totalCreated`): `17`
  * Activas (`active`): `2`
  * Rechazadas (`rejected`): `0`

---

### 3. Recomendaciones de tuning
* **PostgreSQL:** Para un entorno con SSD en contenedor, se recomienda ajustar `random_page_cost` de `4` a `1.1` para favorecer el uso de índices, e incrementar `shared_buffers` al ~25% de la RAM asignada al contenedor en cargas de producción.
* **MongoDB:** Con solo `0.104 MB` en caché de los `3,259 MB` configurados y `96,531` conexiones disponibles, el contenedor tiene amplio margen para crecer sin riesgo de expulsiones frecuentes de caché ni saturación de conexiones.

### Evidencias
![Parámetros clave en PostgreSQL](evidencias/lab45_pg_parametros.png)
![Ajuste de work_mem en sesión PostgreSQL](evidencias/lab45_pg_tuning_sesion.png)
![Caché de WiredTiger en MongoDB](evidencias/lab45_mongo_wiredtiger.png)
![Parámetros de ordenamiento y conexiones en MongoDB](evidencias/lab45_mongo_parametros.png)

---

## Laboratorio 4.6 · Mantenimiento, limpieza y verificación de integridad

### 1. PostgreSQL 16 (`bdventas`)

* **`VACUUM (VERBOSE, ANALYZE) ventas;`:**
  * **Páginas:** `422` en total (`0` eliminadas, `1` escaneada — 0.24%).
  * **Tuplas:** `50,000` vivas (`n_live_tup`), `0` muertas (`n_dead_tup`), `0` eliminadas.
  * **Muestreo de análisis:** `422 de 422` páginas escaneadas, muestra de `30,000` filas, estimación total de `50,000`.
  * **Uso de buffers:** `13 hits, 0 misses, 0 dirtied` (tiempo transcurrido: `0.00 s`).
  * **Marcas de tiempo registradas:**
    * `last_vacuum`: `2026-12-18 07:14:15.891716+00`
    * `last_autovacuum`: `2026-12-18 06:04:19.010803+00`
    * `last_analyze`: `2026-12-18 07:14:15.999728+00`
* **`REINDEX TABLE ventas;`:**
  * Reconstrucción completada sin errores.
  * **Tamaño total de índices tras `REINDEX`:** `1896 kB` (igual al tamaño previo del Lab 4.4, confirmando que no había fragmentación ni *bloat* en los índices).

---

### 2. MongoDB 7.0.43 (`BDventas`)

* **Validación de integridad (`db.ventas.validate({ full: true });`):**
  * **Estado general:** `valid: true`, `repaired: false`, `ok: 1`.
  * **Registros e índices:** `nrecords: 3`, `nIndexes: 3`.
  * **Llaves por índice (`keysPerIndex`):** `_id_: 3`, `estado_1_fecha_venta_1: 3`, `idcliente_1: 3` (todos con `valid: true`).
  * **Errores y advertencias:** `nInvalidDocuments: 0`, `nNonCompliantDocuments: 0`, `warnings: []`, `errors: []`, `extraIndexEntries: []`, `missingIndexEntries: []`, `corruptRecords: []`.
* **Compactación (`db.runCommand({ compact: "ventas" });`):**
  * Resultado: `{ bytesFreed: 0, ok: 1 }`, confirmando que la colección no tenía espacio fragmentado pendiente por liberar.

---

### Interpretación y conclusión
* **PostgreSQL:** La tabla `ventas` mantiene sus `50,000` tuplas íntegras sin registros muertos (`n_dead_tup = 0`), y sus índices conservaron exactamente `1896 kB` después de `REINDEX`.
* **MongoDB:** La validación completa (`full: true`) confirmó consistencia total entre los `3` documentos y los `3` índices sin registros corruptos ni entradas huérfanas, y `compact` finalizó correctamente con `bytesFreed: 0`.

### Evidencias
![VACUUM ANALYZE en PostgreSQL](evidencias/lab46_pg_vacuum.png)
![REINDEX TABLE en PostgreSQL](evidencias/lab46_pg_reindex.png)
![Validación de integridad en MongoDB](evidencias/lab46_mongo_validate.png)
![Compactación en MongoDB](evidencias/lab46_mongo_compact.png)

---

## Laboratorio 4.7 · Respaldo, restauración y plan de recuperación

### 1. Respaldo lógico en PostgreSQL 16 (`postgres-practica`)
* **Comando ejecutado:** `docker exec postgres-practica pg_dump -U postgres -d bdventas -F c -f /tmp/bdventas.backup`
* **Extracción al equipo anfitrión:** `docker cp postgres-practica:/tmp/bdventas.backup .\bdventas.backup`
* **Verificación del archivo:**
  * Nombre: `bdventas.backup`
  * Tamaño: **651,340 bytes** (~651 kB)
  * Formato: Custom (`-F c`), comprimido e ideal para restauración selectiva con `pg_restore`.
* **Comando de restauración (en caso de recuperación):**
  ```cmd
  docker exec -i postgres-practica pg_restore -U postgres -d bdventas --clean --if-exists /tmp/bdventas.backup

## Conclusión General — Unidad IV

A lo largo de los laboratorios **4.1 al 4.7**, se evaluó, optimizó y aseguró la operación de **PostgreSQL 16** (`bdventas`, 50,000 registros) y **MongoDB 7.0.43** (`BDventas`, 3 documentos) desplegados en Docker:

1. **Diagnóstico y optimización de consultas (Labs 4.1 y 4.2):** En PostgreSQL, sustituir funciones sobre columnas (`DATE()`) por rangos de fecha y limitar la proyección redujo el tiempo de ejecución de **19.267 ms a 6.333 ms** (~3× más rápido). En MongoDB, el uso de proyecciones eliminó el envío de campos innecesarios (`PROJECTION_SIMPLE`).
2. **Estrategia de indexación (Lab 4.3):** La creación de índices simples y compuestos transformó escaneos completos (`Seq Scan` / `COLLSCAN`) en búsquedas indexadas (`Bitmap Index Scan` / `IXSCAN`), logrando mejoras de **~7× en PostgreSQL** (de **23.478 ms a 3.351 ms**) y una eficiencia del **100% en MongoDB** al examinar únicamente las llaves y documentos devueltos.
3. **Monitoreo, tuning e integridad (Labs 4.4, 4.5 y 4.6):** PostgreSQL mantuvo un **`ratio_cache` del 100%** con `0` tuplas muertas tras `VACUUM ANALYZE`, y sus índices conservaron **1,896 kB** después de `REINDEX`. MongoDB confirmó consistencia total con `validate({ full: true })` (`valid: true`), `0` bytes liberados tras `compact` y amplio margen de caché en WiredTiger (**0.104 MB** usados de **3,259 MB**).
4. **Respaldo y recuperación (Lab 4.7):** Se generaron y verificaron respaldos lógicos portables en ambos motores (`bdventas.backup` de **651,340 bytes** y `backup_mongo\BDventas` de **775 bytes**), dejando documentado el procedimiento de restauración ante fallos.