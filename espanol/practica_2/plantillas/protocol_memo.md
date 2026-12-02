# Memo del protocolo — Práctica 2

**Equipo:** Andres, Gonzalo, Fernando, Manuel, Diego  
**Fecha:** 2026-10-20

## 1. El protocolo que construimos

| Campo | Reto A — cyber | Reto B — storage |
|---|---|---|
| Procedimiento y parámetros | `StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=2627)` | `GroupKFold(n_splits=5)` |
| Clave de agrupación | `feature_group` | `config_group` |
| Aleatoriedad | el divisor consume la semilla congelada del proyecto, 2627 | `GroupKFold` no consume ninguna |
| Tamaños de los folds de validación | 6.986; 6.986; 6.985; 6.986; 6.985 | 2.440; 2.440; 2.440; 2.435; 2.435 |

Las particiones generadas por el equipo se construyeron antes de leer los ficheros auxiliares publicados. Después se congelaron y se mantuvieron en los notebooks como prueba de comprensión.

## 2. Los invariantes que verificamos

| Invariante | Cómo se comprobó | Resultado |
|---|---|---|
| Ningún grupo exacto de características en ambas partes de un fold de Cyber | intersección de los conjuntos de `feature_group` de los índices de entrenamiento y validación en cada ronda | 0 grupos compartidos en los cinco folds |
| Ninguna configuración de Storage repartida entre folds | intersección de los conjuntos de `config_group` de los índices de entrenamiento y validación en cada ronda | 0 grupos compartidos en los cinco folds |
| Todas las clases de Cyber presentes en cada parte canónica de validación | recuento de valores distintos de `attack_code` por cada `fold_id` publicado | las 10 clases presentes en todos los folds |

Un recuento de solapamiento positivo, o menos de diez clases de Cyber en un fold canónico de validación, habría sido prueba de un fallo del protocolo.

## 3. Qué midió la comparación de protocolos de partición

El estimador y el preprocesado fijados por la asignatura se mantuvieron constantes dentro de cada reto. Solo cambió el protocolo de partición.

| Reto | Agrupado | Sin agrupar / por filas | Diferencia observada |
|---|---:|---:|---:|
| A — macro F1 medio | 0.944165 | 0.944251 | por filas − agrupado = +0.000085 |
| B — MAE(z) medio | 0.209144 | 0.080906 | agrupado − por filas = +0.128238 |

En Cyber, la CV estratificada ordinaria por filas puede colocar filas con un vector de características exactamente idéntico a lados opuestos de un fold. En Storage, el K-fold ordinario por filas puede colocar mediciones replicadas de la misma configuración a lados opuestos. En ambos casos, el conjunto de validación puede contener entonces observaciones que no son independientes de lo que el modelo pudo ver durante el ajuste; el efecto en Storage es especialmente grande porque las cinco réplicas de una configuración tienen predictores idénticos, así que KNN encuentra vecinos de entrenamiento de la misma configuración a distancia cero y la puntuación mide el ruido de las réplicas en lugar del error en una configuración nueva. El efecto en Cyber es despreciable y su signo cambia entre folds, porque solo 83 de las 34.928 filas comparten un vector de características exacto y la partición por filas solo filtra entre 10 y 15 grupos por fold.

Agrupar es lo correcto sea cual sea la diferencia numérica. La puntuación que se busca estima la generalización a un grupo de características exacto distinto en Cyber y a una configuración de almacenamiento no vista en Storage. Una puntuación por filas estima una pregunta más fácil siempre que observaciones vinculadas por grupo crucen la frontera entre entrenamiento y validación.

## 4. La decisión del `log10`

La latencia de Storage es estrictamente positiva y va desde unos 1.16e5 ns hasta 2.53e9 ns, más de cuatro órdenes de magnitud. La distribución en bruto es muy asimétrica a la derecha. En la escala original, el mismo error de predicción proporcional produce un error absoluto mucho mayor en el extremo de latencia alta, así que el MAE en bruto da mucha más influencia a las latencias más grandes solo por la escala de las unidades.

Por tanto adoptamos `z = log10(latency_ns)`. Esta representación monótona del objetivo conserva el orden mientras cambia la "moneda" de la pérdida: diferencias iguales en `z` corresponden a factores multiplicativos iguales en la escala física. Eso hace que errores proporcionales comparables sean comparables en configuraciones de latencia baja y alta. La decisión se basa en la escala, la moneda de la pérdida y la estructura del objetivo, no en qué puntuación de demostración salió menor.

Las métricas en escala logarítmica se calculan directamente a partir de `z` y `z_hat`. Para una métrica física, primero invertimos cada predicción con `latency_ns_hat = 10 ** z_hat` y solo entonces la comparamos con la latencia original. `10 ** MAE(z)` no se presenta como un error en nanosegundos.

## 5. El contrato de métricas

| Reto | Métrica principal | Por qué encaja con el problema de ingeniería | Preocupación operativa secundaria |
|---|---|---|---|
| A — cyber | macro F1 | cada una de las diez clases de ataque contribuye por igual, así que una clase rara no puede quedar oculta por las clases grandes | recall de ransomware y carga de falsas alarmas, analizados en P2.5 |
| B — storage | MAE(z) | informa del error absoluto típico en la moneda logarítmica adoptada sin elevar al cuadrado los residuos grandes | MAE físico en nanosegundos tras la transformación inversa |

Cyber informa además de weighted F1, accuracy, precisión/recall/F1 por clase con su soporte y una matriz de confusión con nombres de clase. Storage informa además de RMSE(z), R2(z) y un MAE_ns correctamente invertido.

## 6. Declaración que cierra la base de la comparación principal

| Reto | Base de información predictiva congelada | Representación congelada | Decisiones específicas del método |
|---|---|---|---|
| A — cyber | 11 predictores de origen distribuidos | `log1p` en los ocho predictores numéricos | codificación categórica y escalado exigido por el método |
| B — storage | 9 predictores de origen distribuidos | objetivo `z = log10(latency_ns)` | codificación categórica y escalado exigido por el método |

`row_id`, `feature_group`, `config_group` y `fold_id` nunca son entradas del estimador. En P2 no se introduce ninguna característica predictiva derivada. Por tanto, las filas de la comparación principal son comparaciones de pipelines, salvo que una entrega posterior mantenga explícitamente constante la representación predictiva o vuelva a ejecutar las familias anteriores con la misma representación.

## 7. Qué adoptamos y cuándo

Nuestras propias construcciones de folds y los informes de invariantes se congelaron en P2.2 antes de leer los ficheros auxiliares publicados. En ambos retos las particiones coinciden exactamente con las canónicas. La única discrepancia es la numeración: nuestros bucles numeraban los folds del 1 al 5, mientras que los ficheros canónicos usan del 0 al 4. Tras normalizar esa convención de etiquetas, la coincidencia es del 100 % fila a fila. A partir de P2.2(g), todos los resultados de desarrollo puntuados de ambos notebooks usan la asignación canónica publicada.

# Memo del protocolo — Práctica 3

**Equipo:** Andres, Gonzalo, Fernando, Manuel, Diego  
**Fecha:** 2026-11-08

## 1. El protocolo que mantuvimos

| Campo | Reto A — cyber | Reto B — storage |
|---|---|---|
| Procedimiento | `StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=2627)` canónico, leído de `cyber_folds.csv` | `GroupKFold(n_splits=5)` canónico, leído de `storage_folds.csv` |
| Clave de agrupación | `feature_group` | `config_group` |
| Tamaños de los folds de validación | 6.986; 6.986; 6.985; 6.986; 6.985 | 2.440; 2.440; 2.440; 2.435; 2.435 |
| Qué cambió respecto a P2 | familia de modelos (logística multinomial) y codificación categórica | familia de modelos (lineal, Ridge, Lasso) y codificación categórica |

En P3 no se reconstruyó ninguna partición. Cada objeto aprendido (vocabulario one-hot, escalador, modelo) se ajusta con la parte de entrenamiento de cada fold y se aplica sin cambios a su parte de validación. `PROJECT_RANDOM_STATE = 2627` se imprime en la primera celda de ambos notebooks.

## 2. La ruta de interpretación exigida

| Elemento | Reto A — cyber | Reto B — storage |
|---|---|---|
| Niveles de referencia (indicador eliminado) | `proto=tcp`, `service=-`, `conn_state=SF` | `load_type=random`, `io_type=write`, `raid=4+1`, `device_type=nvme` |
| Motivo | bases frecuentes y fáciles de leer operativamente | bases frecuentes; `4+1` es el ejemplo de RAID del enunciado |
| Predictores numéricos | `log1p` y después `StandardScaler` dentro del fold | `StandardScaler` dentro del fold |
| Penalización y pesos | `penalty=None`, `class_weight=None`, `lbfgs`, `max_iter=1000`, `tol=5e-4`, impresos desde `get_params()` | ninguna para `LinearRegression`; Ridge y Lasso solo en P3.4 |
| Política para niveles no vistos | `handle_unknown="ignore"`: todo ceros, que equivale a la referencia declarada | la misma política |

## 3. Los invariantes que verificamos

| Invariante | Cómo se comprobó | Resultado |
|---|---|---|
| Cada nivel de referencia declarado aparece en cada parte de entrenamiento | recuento de filas del nivel de referencia en cada parte de entrenamiento | presente en los cinco folds, para los tres predictores de cyber y los cuatro de storage |
| Niveles de validación no vistos | comparación de los conjuntos de niveles de entrenamiento y validación por fold | cyber: `service=gssapi` aparece una vez en el fold 3 y se codifica como la referencia; storage: ninguno |
| Modelo de probabilidad invariante a la parametrización | reconstrucción de las probabilidades a partir de `w_c = beta_c - beta_r`, `b_c = a_c - a_r` y comparación con `predict_proba` | diferencia absoluta máxima 3.9e-16 |
| Ninguna regularización activa en el ajuste de cyber | impresión de `penalty`, `C`, `l1_ratio`, `class_weight` | `penalty=None`, `class_weight=None` |

## 4. La decisión de parametrización

`coef_` tiene forma (10, 30): un vector por clase y ninguna clase fijada a cero. Es la parametrización simétrica de scikit-learn. La librería no elige ni guarda una clase de referencia. Elegimos `normal` como clase de referencia de la asignatura porque es la base operativa natural, y obtuvimos los coeficientes con categoría base mediante nuestra propia resta. A lo largo de todo el trabajo se mantienen separados tres objetos: las probabilidades del modelo, los coeficientes simétricos guardados y los coeficientes respecto a la clase de referencia. Cada frase sobre odds ratios nombra ambas clases y, para un predictor categórico, el nivel y su nivel de referencia declarado. Los predictores originales categóricos y numéricos nunca se ordenan entre sí por el tamaño bruto de sus coeficientes.

## 5. El contrato de métricas

| Reto | Métrica principal | Qué se informa en P3 |
|---|---|---|
| A — cyber | macro F1 | media 0.827519, rango entre folds 0.007422; weighted F1 0.848197; accuracy 0.850235; precisión/recall/F1 por clase con su soporte; matriz de confusión con nombres de clase |
| B — storage | MAE(z) | media 0.198146, rango entre folds 0.011054; RMSE(z) 0.270346; R²(z) 0.896356; un MAE_ns de 16.289.769 ns calculado tras invertir cada predicción con `10 ** z_hat` |

`10 ** MAE(z)` nunca se presenta como un error en nanosegundos. Ransomware (soporte 208) se interpreta junto a su soporte: precisión 0.933, recall 0.9375, F1 0.935. La clase más débil de cyber es `mitm` (recall 0.361, soporte 805).

## 6. Qué midió la comparación con la Práctica 2

Ambas familias se puntúan sobre los mismos cinco folds canónicos, así que la comparación es pareada. Las diferencias siguen la convención de la asignatura: macro F1 `nuevo − P2`, MAE(z) `P2 − nuevo`, de modo que un valor positivo significa que la nueva familia lo hizo mejor.

| Reto | Modelo P3 frente a KNN P2 | Diferencia pareada media | Desviación típica entre folds | Folds en los que P3 es mejor |
|---|---|---|---|---|
| A — macro F1 | logística multinomial | −0.118038 | 0.002098 | 0 de 5 |
| B — MAE(z) | LinearRegression | −0.019509 | 0.003677 | 0 de 5 |
| B — MAE(z) | Ridge (alpha 31.6228) | −0.019383 | 0.003730 | 0 de 5 |
| B — MAE(z) | Lasso (alpha 0.00316228) | −0.018944 | 0.003861 | 0 de 5 |

El cambio tiene el mismo signo en los cinco folds en ambos retos y es grande en relación con la variación entre folds. Es solo una afirmación descriptiva: la dispersión entre folds no es un test de significación y no afirmamos significación estadística.

Las filas de la comparación principal son **comparaciones de pipelines**, no comparaciones aisladas de familias de estimadores. P3 cambia la representación categórica (one-hot con eliminación de la referencia y escalado ajustado por fold) junto con la familia de modelos, y el KNN de P2 no se volvió a ejecutar con esa representación. Por tanto, la evidencia permite afirmar algo sobre los dos pipelines entregados, no sobre la familia del estimador por sí sola.

## 7. La decisión de regularización (Reto B)

El `LinearRegression` sin regularizar se mantiene en la comparación como comparador. La matriz de diseño tiene 12.190 filas y 13 columnas, rango 13 y número de condición de aproximadamente 8.24, así que no es ancha ni está cerca de ser deficiente en rango. En la rejilla declarada `alpha = logspace(-4, 2, 13)`, el mejor MAE(z) medio es 0.198020 para Ridge y 0.197580 para Lasso, frente a 0.198146 sin regularizar; el Lasso seleccionado pone exactamente a cero 2 de los 13 coeficientes. Estos movimientos son mínimos, y el problema no da ninguna razón estructural para la dispersión (sparsity). Por eso mantenemos el ajuste sin regularizar como modelo lineal interpretable principal, con Ridge como alternativa más segura si los predictores correlacionados llegaran a preocupar.

## 8. Qué añadimos y qué no cambiamos

`comparativa.csv` mantiene sin cambios las cuatro filas de la Práctica 2 y añade cuatro filas de la Práctica 3 con la columna `route` rellena (`primary`). `features.md` incorpora una sección fechada de la Práctica 3: solo cambios de representación, ninguna característica predictiva derivada. No se ejecutó la variante regularizada opcional del Reto A.
