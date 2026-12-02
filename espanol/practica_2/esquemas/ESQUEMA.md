# Esquemas de entrega

Dos ficheros de este directorio definen el formato de entrega de los dos retos del proyecto.
Cada uno contiene **la línea de cabecera y nada más**: el esquema, sin datos.

| Fichero | Cabecera |
|---|---|
| `cyber_submission_template.csv` | `row_id,attack_code` |
| `storage_submission_template.csv` | `row_id,latency_ns` |

Los mismos dos ficheros están replicados en `Proyecto/datos/cyber/` y `Proyecto/datos/storage/`.

## Por qué están vacíos

Una plantilla con filas os diría dos cosas que no debéis saber antes del
bloqueo del modelo: **qué valores de `row_id` están en la partición final oculta** y **cuántas filas
tiene esa partición**. Ninguna de las dos forma parte del formato, y ninguna se publica antes. Por eso las
plantillas contienen el formato y nada más.

La columna `row_id` se rellena a partir de la **tabla de características del test final publicada** — que llega
solo después de congelar el bloqueo del modelo de la Práctica 5, en la única ubicación canónica
`Proyecto/final_test/` — o, para el simulacro de la Práctica 2, a partir de un subconjunto de desarrollo que elijáis
vosotros. Ver `Proyecto/final_test/README.md`.

## Cómo es un fichero bien formado

Los valores de `row_id` de abajo son **marcadores ilustrativos**, no identificadores reales de ninguna
partición de los datos de esta asignatura.

```
row_id,attack_code
<row_id_1>,5
<row_id_2>,0
<row_id_3>,8
```

```
row_id,latency_ns
<row_id_1>,1183157.35
<row_id_2>,49966427.5
<row_id_3>,204811.0
```

## Las reglas que comprueba el validador

Ambos retos:

* la cabecera es exactamente la de la tabla de arriba, con las columnas en ese orden;
* el conjunto de `row_id` es **exactamente** el conjunto de `row_id` de la tabla de características publicada, con cada valor
  apareciendo una vez — sin valores ausentes, sin duplicados, sin extras;
* la columna de predicción es numérica, finita y no `NaN`.

Reto A (ciberseguridad):

* `attack_code` es un entero **dentro de los diez códigos de clase declarados**, que se leen de
  `cyber_class_codes.json`. Ese fichero es un **argumento obligatorio** del validador: no se
  adivina a partir del directorio en el que esté la tabla de características, y una llamada de ciberseguridad
  hecha sin él se **rechaza**, nunca se da por buena.

Reto B (almacenamiento):

* `latency_ns` es la predicción **en escala física, en nanosegundos**, estrictamente
  positiva. Un fichero con la representación de modelado `z = log10(latency_ns)` es una entrega *incorrecta*,
  no una reescalada — y como cualquier `z` plausible es un número positivo finito pequeño,
  el validador **no puede** detectar ese error por vosotros. Comprobad vosotros la magnitud.

## Comprobar un fichero

Tras el bloqueo de la Práctica 5, desde `Proyecto/`:

```
python3 herramientas/validate_submission.py cyber   my_cyber_submission.csv \
        final_test/cyber_final_test_features.csv   datos/cyber/cyber_class_codes.json
python3 herramientas/validate_submission.py storage my_storage_submission.csv \
        final_test/storage_final_test_features.csv
```

Para el simulacro de la Práctica 2, la tabla de características es un subconjunto de desarrollo que construís vosotros, así que
el segundo argumento es ese fichero; el fichero de códigos de clase es el mismo en ambos casos.
Tened en cuenta que la tabla de características y el fichero de códigos de clase están en **directorios distintos**: por eso
los códigos de clase se pasan siempre explícitamente.

El validador **no lee ningún fichero de objetivos y no devuelve ninguna puntuación**, así que no revela nada de la
partición oculta y no hay límite de veces que podáis ejecutarlo.
