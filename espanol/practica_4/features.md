# `features.md` — registro tipado de características

**Equipo:** Andres, Gonzalo, Fernando, Manuel, Diego  
**Entrega:** acumulativo hasta P4  
**Fecha:** 2026-11-22

## Base congelada

| Reto | Base de información predictiva congelada | Representación congelada |
|---|---|---|
| A — cyber | los once predictores de origen distribuidos | `log1p` en los ocho predictores numéricos |
| B — storage | los nueve predictores de origen distribuidos | objetivo `z = log10(latency_ns)` desde P2.3; solo el escalado de predictores que exija el método |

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
| 2026-10-20 | P2 | cyber | `log1p(...)` en los ocho predictores numéricos | transformación monótona de cada predictor numérico existente | comprime rangos numéricos muy distintos antes de un modelo basado en distancias; no añade información predictiva nueva | transformación de representación | principal |
| 2026-10-20 | P2 | storage | `block_size` | tamaño de bloque de E/S distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `n_jobs` | número de trabajos distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `iodepth` | profundidad de E/S distribuida | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `read_fraction` | fracción de lectura distribuida | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `load_type` | tipo de carga distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `io_type` | tipo de E/S distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `raid` | configuración RAID distribuida | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `n_disks` | número de discos distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `device_type` | tipo de dispositivo distribuido | columna de origen | característica de origen | principal |
| 2026-10-20 | P2 | storage | `z = log10(latency_ns)` | representación monótona del objetivo positivo | hace multiplicativa la "moneda" de la pérdida en un objetivo que abarca más de cuatro órdenes de magnitud | transformación de representación (objetivo) | principal |

`row_id`, `feature_group`, `config_group` y `fold_id` son identificadores o metadatos de evaluación y no son características del estimador. En P2 no se introduce ninguna característica predictiva derivada.

## Entradas de representación de la Práctica 3

La base de información predictiva sigue congelada desde la Práctica 2. La Práctica 3 no introduce ninguna característica predictiva de origen nueva; las entradas de abajo documentan la representación que exige el modelo para obtener coeficientes lineales/logísticos interpretables.

| Fecha | Entrega | Reto | Característica / transformación | Definición | Motivación | Tipo | Ruta |
|---|---|---|---|---|---|---|---|
| 2026-11-09 | P3 | cyber | one-hot con eliminación de la referencia para `proto`, `service`, `conn_state` | un indicador por cada nivel que no es de referencia; referencias `tcp`, `-`, `SF`; niveles no vistos tratados con `ignore` | permite leer los coeficientes categóricos como contrastes nivel-frente-a-referencia | transformación de representación | principal |
| 2026-11-09 | P3 | cyber | StandardScaler tras la representación numérica congelada `log1p` | resta de la media y escalado por la desviación típica del fold de entrenamiento en los ocho predictores numéricos | pone los coeficientes numéricos en una escala común de una desviación típica | transformación de representación | principal |
| 2026-11-09 | P3 | storage | one-hot con eliminación de la referencia para `load_type`, `io_type`, `raid`, `device_type` | referencias `random`, `write`, `4+1`, `nvme`; niveles no vistos tratados con `ignore` | permite leer los coeficientes categóricos como contrastes nivel-frente-a-referencia | transformación de representación | principal |
| 2026-11-09 | P3 | storage | StandardScaler en los cinco predictores numéricos | resta de la media y escalado por la desviación típica del fold de entrenamiento | pone los coeficientes numéricos en una escala común de una desviación típica | transformación de representación | principal |

En la Práctica 3 no se añade información predictiva derivada. `row_id`, los metadatos de agrupación y `fold_id` siguen excluidos de las entradas del estimador.

## Práctica 4 — 2026-11-21 (anexo; se conservan las entradas originales de P2)

| Fecha | Entrega | Reto | Característica | Definición | Motivación | Tipo | Ruta |
|---|---|---|---|---|---|---|---|
| 2026-11-21 | P4 | cyber | one-hot completo de `proto`, `service`, `conn_state` | se conservan todos los niveles indicadores de cada categoría | representación para las divisiones del árbol sin eliminar niveles | transformación de representación | principal |
| 2026-11-21 | P4 | cyber | se mantiene `log1p` en las ocho características numéricas | transformación monótona heredada de P2, sin escalado estándar | respeta la representación numérica congelada y excluye un escalado innecesario para el árbol | transformación de representación | principal |
| 2026-11-21 | P4 | storage | one-hot completo de las cuatro características nominales | se conservan todos los niveles; características numéricas en bruto | representación para el árbol sin escalado estándar | transformación de representación | principal |

En P4 no se introduce ninguna característica predictiva derivada nueva.
