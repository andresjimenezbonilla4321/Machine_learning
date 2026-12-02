# Reto B — predicción de la latencia de almacenamiento: procedencia y condiciones de uso

## Fuente y atribución

| Campo | Valor |
|---|---|
| Conjunto de datos | **Data Storage System Performance** |
| Entidad | **HSE-LAMBDA**, repositorio `digital-twin` |
| Cita | *Performance Modeling of Data Storage Systems Using Generative Models*, **IEEE Access 13:49643–49658, 2025**, doi **`10.1109/ACCESS.2025.3552409`** |
| Licencia | **Apache-2.0** |
| Fichero usado | `dataset.tar.gz` de la rama `master` de los autores |

**La asignatura no generó estos datos y no afirma haberlos generado.** Lo que es
propio de la asignatura es la construcción: la exclusión de una variable atajo, la conservación de réplicas,
la partición consciente de los grupos, la convención del objetivo y la partición final oculta.

| Fichero | Bytes | SHA-256 |
|---|---:|---|
| `dataset.tar.gz` (origen, **no distribuido**) | 6,775,657 | `e86467c1f92f595672d3c000a049bffba774ff1eef90c078439b5e747f29d3b1` |

Forma: 366.444 filas × 13 columnas, en cuatro subconjuntos — `cache`, `hdd_sequential`, `ssd_random`,
`ssd_sequential`.

## La construcción, tal como se aceptó en DEC-077 §B

1. **La unidad de generalización es una configuración, no una fila.** Solo existen **3.048 vectores de
   configuración distintos** en las 366.444 mediciones; cada uno se midió entre 60 y 180
   veces. A un modelo evaluado con una partición aleatoria de *filas* se le pide predecir configuraciones que
   ya ha visto, y esa no es la pregunta de ingeniería.
2. **`iops` se excluye y no se distribuye en absoluto.** Es una segunda salida medida de la
   misma ejecución, ligada algebraicamente a la latencia mediante la relación de colas entre concurrencia
   y rendimiento; un modelo que la recibe resuelve la tarea sin aprender nada sobre la
   configuración.
3. **Se excluye `offset`** — es constante en todas las filas — y **se excluye `id`**: es
   un identificador asociado a la ejecución/configuración, **no** interviene en la agrupación y no hace
   falta para construir la agrupación de la asignatura.
4. **Se eliminan 70 filas con `lat == 0`**: no se completó ninguna E/S, así que no hay latencia que predecir.
5. **La agrupación se define por el vector visible de configuración de nueve variables** —
   `block_size`, `n_jobs`, `iodepth`, `read_fraction`, `load_type`, `io_type`, `raid`,
   `n_disks`, `device_type` — a partir del cual se construye la clave de la asignatura `config_group`.
6. **Se conservan cinco réplicas por configuración.** Las puntuaciones se estabilizan a partir de cinco, así que
   conservar más solo cuesta tiempo de ejecución y no aporta nada más.
7. **La partición desarrollo/oculta está agrupada por configuración**, siguiendo la propia construcción
   entrenamiento/test de los autores del conjunto de datos. Configuraciones compartidas entre las dos particiones: **0**.
8. **El objetivo distribuido es `latency_ns` en bruto.** La representación de modelado no se
   distribuye: la descubrís y la justificáis en la Práctica 2, y a partir de ahí queda congelada
   para el resto del proyecto.
9. **Los metadatos de agrupación se distribuyen por separado**, en `storage_groups.csv`, y **nunca son una
   entrada del estimador**.

### Ficheros derivados de la asignatura

| Fichero | Columnas | Bytes | SHA-256 |
|---|---|---:|---|
| `storage_development.csv` | `row_id`, 9 características de configuración/carga de trabajo, `latency_ns` | 663,916 | `f8954ad6874b0d6b8a888413bc0b1497a9b6285694eaf724a74e5e05bc487d10` |
| `storage_groups.csv` | `row_id`, `config_group` | 141,960 | `13e72acd28e60b8ff806b8bb2527ea661865044badf0f3b172939e6a3325bdd8` |
| `storage_submission_template.csv` | `row_id`, `latency_ns` — **la línea de cabecera y nada más** | 18 | `b5f9b356f482cd50620f66603cb113272ff01ae10f87f26a172d225334042f75` |

Partición de desarrollo: **12.190 filas = 2.438 configuraciones × exactamente 5 réplicas**.

### Las nueve características distribuidas

| Característica | Tipo | Dominio en la tabla de desarrollo |
|---|---|---|
| `block_size` | numérica | 9 valores, 4 … 1024 |
| `n_jobs` | numérica | 42 valores, 1 … 64 |
| `iodepth` | numérica | 32 valores, 1 … 32 |
| `read_fraction` | numérica | 101 valores, 0 … 100 |
| `n_disks` | numérica | 15 valores, 3 … 24 |
| `load_type` | **nominal** | `random`, `sequential` |
| `io_type` | **nominal** | `read`, `write` |
| `raid` | **nominal** | `1+1`, `2+1`, `2+2`, `4+1`, `4+2`, `8+2` |
| `device_type` | **nominal** | `hdd`, `nvme` |

`raid` parece numérica y no lo es: `4+2` es un esquema de redundancia, no una cantidad. Tratarla como
un número supone un orden y un espaciado que los datos no tienen.

La `latency_ns` medida en la partición de desarrollo va aproximadamente de **1,2 × 10⁵** a
**2,5 × 10⁹** nanosegundos — más de cuatro órdenes de magnitud, y con fuerte asimetría a la derecha.
Esa observación es el punto de partida del ejercicio de representación del objetivo de la Práctica 2; la
conclusión la tenéis que argumentar vosotros, no la afirmamos aquí.

## Qué no está aquí

Existe una partición final de test oculta y sus objetivos **nunca** se distribuyen. Las *características*
del test final solo se publican después de congelar vuestro bloqueo del modelo (Práctica 5), en la única
ubicación canónica `Proyecto/final_test/` y en ningún otro sitio.

**Aquí no se publica ninguna puntuación de referencia ni de viabilidad.** Las puntuaciones obtenidas durante el propio
estudio de diseño de la asignatura no son objetivos para vosotros, no son valores esperados y se omiten a propósito
de todo el material para estudiantes.

## No es una afirmación de ingeniería de almacenamiento

Es un **banco de pruebas docente** construido a partir de una campaña de mediciones publicada sobre un hardware
concreto. Nada de lo calculado en las Prácticas 2–5 es una afirmación sobre los sistemas de almacenamiento en general.
