# `Proyecto/final_test/` — la única ubicación canónica de publicación tras el bloqueo

Este directorio es **el único lugar** donde se publican las tablas de **características** del test final:

| Fichero | Se publica |
|---|---|
| `cyber_final_test_features.csv` | después de congelar el bloqueo del modelo de la Práctica 5 |
| `storage_final_test_features.csv` | después de congelar el bloqueo del modelo de la Práctica 5 |

**Ahora mismo este directorio solo contiene esta nota.** No es un error. Antes del bloqueo
no hay ningún fichero del test final visible para los estudiantes en ningún lugar del árbol de la asignatura, con ningún nombre, en
ningún otro directorio — y ninguna entrega anterior a la Práctica 5 depende de uno.

## Por qué las características llegan tarde y los objetivos no llegan nunca

Los **objetivos** no se distribuyen nunca, en ningún momento ni de ninguna forma. Solo se publican las características,
y solo después del bloqueo, para que la única puntuación final oculta mida un modelo
elegido sin tener en cuenta la partición final.

Por eso el simulacro del formato de entrega de la Práctica 2 usa un **subconjunto de desarrollo** que elegís
vosotros en lugar de la tabla final de características. El esquema es idéntico, que es justo
el objetivo del simulacro: el formato queda resuelto tres entregas antes de que importe.

## Qué podéis y qué no podéis hacer con las características publicadas cuando lleguen

Podéis: leerlas, construir la matriz de diseño que espera vuestro pipeline **ya bloqueado**,
predecir y escribir la entrega.

No podéis: reajustar, reoptimizar, volver a seleccionar, fijar umbrales, calibrar ni cambiar absolutamente nada en el
pipeline después del bloqueo. El bloqueo del modelo en `model_lock.md` es el compromiso, y cualquier
cambio posterior al bloqueo en el modelo o el pipeline antes de la única entrega supone una penalización automática
de método.

Hay **una** sola entrega. Comprobad primero su formato con
`herramientas/validate_submission.py` — ese validador no lee ningún fichero de objetivos y no devuelve ninguna
puntuación, así que podéis ejecutarlo tantas veces como queráis.
