# `features.md` — registro tipado de características

**Equipo:** Andres, Gonzalo, Fernando, Manuel, Diego · **Acumulativo:** se añade a este fichero en cada entrega y
**se fecha cada añadido**. Nunca se borra una entrada anterior.

Es un **registro tipado, no una lista libre**. Cada entrada incluye su definición, su
motivación, la entrega en la que se introdujo, su **tipo** y su **ruta**.

## Los tres tipos

| Tipo | Significado |
|---|---|
| **característica de origen** | una columna distribuida por la asignatura, usada tal cual |
| **transformación de representación** | escalado, codificación o un cambio **monótono** de un predictor numérico existente — preprocesado que **no añade información predictiva nueva** |
| **característica predictiva derivada** | un predictor realmente **nuevo** construido a partir de dos o más columnas de origen, o de una de forma no monótona |

## Las dos rutas

| Ruta | Significado |
|---|---|
| **principal** | usa solo la base de información predictiva congelada al final de la Práctica 2. Solo las filas `primary` pueden leerse como comparación de familias de modelos. |
| **extensión** | una extensión de ingeniería. Bienvenida, se informa en sus propias filas de comparación y nunca es una comparación de familias. |

**No se puede derivar nada de una columna que no se haya distribuido, y no se puede derivar nada
de `row_id`.**

## Cuál es la base congelada

| Reto | Base de información predictiva congelada | Representación congelada |
|---|---|---|
| A — cyber | los **once** predictores de origen distribuidos | `log1p` en los ocho predictores numéricos, declarado como transformación de representación |
| B — storage | los **nueve** predictores de origen distribuidos | ninguna más allá del escalado que exija el método; la representación del **objetivo** `z = log10(latency_ns)` se congela en P2.3 |

Las transformaciones que exige el método — escalado cuando el método lo necesita, codificación categórica,
el objetivo `log10` — siguen siendo propias de cada familia, y la evidencia se presenta entonces como
**comparación de pipelines**.

## Registro

| Fecha | Entrega | Reto | Característica | Definición | Motivación | Tipo | Ruta |
|---|---|---|---|---|---|---|---|
| 2026-10-20 | P2 | cyber | `proto` | protocolo de transporte distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | cyber | `service` | servicio de red distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | cyber | `conn_state` | estado de conexión distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | cyber | `duration` | duración de la conexión distribuida | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | cyber | `src_bytes` | número de bytes de origen distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | cyber | `dst_bytes` | número de bytes de destino distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | cyber | `missed_bytes` | número de bytes perdidos distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | cyber | `src_pkts` | número de paquetes de origen distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | cyber | `src_ip_bytes` | número de bytes IP de origen distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | cyber | `dst_pkts` | número de paquetes de destino distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | cyber | `dst_ip_bytes` | número de bytes IP de destino distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `block_size` | tamaño de bloque de E/S distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `n_jobs` | número de trabajos distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `iodepth` | profundidad de E/S distribuida | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `read_fraction` | fracción de lectura distribuida | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `load_type` | tipo de carga distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `io_type` | tipo de E/S distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `raid` | configuración RAID distribuida | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `n_disks` | número de discos distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `device_type` | tipo de dispositivo distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | cyber | `log1p(...)` en los ocho predictores numéricos | transformación monótona de predictores existentes | reduce las diferencias extremas de escala y la asimetría antes de estandarizar | transformación de representación | principal |
| 2026-10-20 | P2 | storage | `z = log10(latency_ns)` | representación del objetivo | objetivo positivo que abarca más de cuatro órdenes de magnitud, error relativo en lugar de absoluto como "moneda", se elimina la asimetría en bruto; ver la justificación de P2.3 y la demostración agrupada bruto-frente-a-log | transformación de representación (objetivo) | principal |

## Si queréis una característica predictiva derivada en vuestro candidato final de despliegue

Tenéis que hacer **exactamente una** de estas dos cosas, y decir cuál:

1. **volver a ejecutar los modelos de comparación anteriores relevantes con la misma nueva base de características**, para que
   las familias se comparen otra vez con la misma información; o
2. **declarar explícitamente**, en el notebook y en el model lock, que la puntuación resultante
   **no** es una comparación aislada de familias de modelos.

Ninguna de las dos opciones se penaliza. No hacer ninguna sin decirlo, sí.
