# Memo del protocolo — Práctica 2

**Equipo:** Andres, Gonzalo, Fernando, Manuel, Diego  
**Fecha:** 2026-10-20

## 1. Protocolo de evaluación

La Práctica 2 fija el protocolo de evaluación que se reutilizará en las entregas posteriores.

| Elemento | Reto A — cyber | Reto B — storage |
|---|---|---|
| Procedimiento | `StratifiedGroupKFold` de 5 folds | `GroupKFold` de 5 folds |
| Clave de agrupación | `feature_group` | `config_group` |
| Estratificación | `attack_code`, en la medida en que lo permite la restricción de grupos | no aplica |
| Aleatoriedad en nuestra construcción | divisor con barajado y `PROJECT_RANDOM_STATE = 2627` | ninguna; `GroupKFold` es determinista |
| Referencia canónica tras P2.2(f) | `cyber_folds.csv` | `storage_folds.csv` |

Primero creamos y congelamos nuestras propias construcciones de folds. Cuando se publicaron los ficheros de folds de la asignatura, nuestras dos particiones coincidían exactamente con las canónicas tras convertir nuestras etiquetas temporales de fold `1..5` a las etiquetas de la asignatura `0..4`. A partir de P2.2(g), todos los resultados de desarrollo puntuados usan la asignación canónica de folds.

## 2. Invariantes de agrupación y comparación de particiones

En Cyber, ningún `feature_group` puede aparecer a la vez en entrenamiento y validación en el mismo fold. Nuestra construcción agrupada tenía cero grupos compartidos en los cinco folds. Un `StratifiedKFold` por filas sí separaba grupos de características exactos, con 13, 13, 14, 10 y 15 grupos compartidos en las cinco rondas.

En Storage, las cinco mediciones replicadas de un `config_group` deben permanecer juntas. El protocolo agrupado volvió a dar cero grupos compartidos en todos los folds, mientras que el `KFold` ordinario por filas repartía muchas configuraciones entre entrenamiento y validación.

La comparación fija de protocolos de partición solo cambiaba el método de división. En Cyber, el macro F1 medio agrupado fue **0.9442** y el medio por filas **0.9443**, una diferencia de unos **+0.0001** a favor de la partición por filas. Esa pequeña diferencia no hace preferible la validación por filas: el protocolo agrupado es necesario porque la puntuación pretende estimar la generalización a un grupo de características exacto distinto.

En Storage, el MAE(z) agrupado fue **0.209144** y el MAE(z) por filas **0.081213**. La estimación por filas es muy optimista porque las mediciones replicadas de una misma configuración pueden aparecer a ambos lados de la partición. KNN puede entonces predecir una réplica de validación usando filas de entrenamiento de la misma configuración, lo que es más fácil que generalizar a una configuración no vista.

## 3. Representación del objetivo de Storage

`latency_ns` es estrictamente positiva y muy asimétrica a la derecha. En los datos de desarrollo va desde unos **116.066 ns** hasta **2,53 × 10^9 ns**, más de cuatro órdenes de magnitud.

Por tanto modelamos

`z = log10(latency_ns)`.

Esta elección se basa en la escala y la estructura del objetivo, no en escoger la puntuación de demostración que salga menor. En la escala original, el mismo error proporcional produce un error absoluto mucho mayor para una configuración de latencia alta que para una de latencia baja. En la escala log10, una diferencia fija corresponde a un error multiplicativo, así que errores proporcionales comparables tienen una importancia comparable en todo el rango de latencias.

La regla para informar en escala física está fijada: las métricas sobre `z` se calculan directamente a partir de `z` y `z_hat`; cuando se necesita una métrica en nanosegundos, primero se invierten las predicciones con `latency_ns_hat = 10 ** z_hat` y después se calcula la métrica frente a la latencia original. `10 ** MAE(z)` no es un error en nanosegundos.

## 4. Contrato de métricas

En el Reto A, la métrica principal es **macro F1**. Da el mismo peso a cada una de las diez clases, lo que importa porque ransomware es rara. Los resultados de apoyo incluyen weighted F1, accuracy, precisión/recall/F1 por clase con su soporte, y la matriz de confusión. P2.5 añade el análisis ROC/AUC uno-contra-el-resto y Brier para ransomware y evalúa el conjunto fijo de umbrales.

En el Reto B, la métrica principal es **MAE(z)**. Las métricas de apoyo son RMSE(z), R2(z) y un MAE en nanosegundos calculado solo tras invertir la transformación de las predicciones.

## 5. Base de información predictiva

La base de información predictiva congelada es el conjunto de predictores de origen distribuidos: once para Cyber y nueve para Storage. Los metadatos de agrupación, los identificadores de fold y `row_id` nunca son entradas del estimador. La representación de los predictores puede cambiar más adelante cuando una familia de modelos lo requiera, siempre que use la misma información de origen congelada. La representación del objetivo de Storage, `z = log10(latency_ns)`, queda fijada desde P2.3.

Por tanto, salvo que dos familias de modelos usen también la misma representación predictiva, los resultados posteriores se describen como **comparaciones de pipelines**, no como efectos aislados de la familia del estimador.
