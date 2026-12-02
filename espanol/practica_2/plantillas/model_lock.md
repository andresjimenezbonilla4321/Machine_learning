# `model_lock.md` — el bloqueo final del modelo

**Equipo:** _(identificador del equipo)_ · **Congelado el:** _(fecha y hora)_

> **Este fichero se escribe y se entrega ANTES de que se publiquen las características del test final.** Una vez
> congelado, no puede cambiar nada del modelo, del pipeline ni de la configuración antes de la
> única entrega. Un cambio posterior al bloqueo supone una penalización automática de método, igual que una
> explicación a posteriori del resultado oculto que equivalga a reajustar después de verlo.

Completad un bloque por reto.

---

## Reto A — ciberseguridad

| Campo | Entrada |
|---|---|
| **Familia de modelos elegida** | |
| **Por qué esta familia y no la de la siguiente mejor media** | |
| **Pipeline de preprocesado completo** — con detalle suficiente para volver a ejecutarlo | |
| **Definición de las características** — con referencia a `features.md` | |
| **Ruta de cada característica del pipeline bloqueado** — `primary` o `extension` | |
| **Si se incluye alguna característica predictiva derivada:** ¿volvisteis a ejecutar las familias anteriores con la misma base, o declaráis que no es una comparación aislada de familias? | |
| **Hiperparámetros, completos** | |
| **Parámetros de parada** *(si se bloquea un MLP)* — `solver`, `early_stopping`, `tol`, `n_iter_no_change`, `max_iter`, `learning_rate`, `momentum`, `nesterovs_momentum` | |

### Rendimiento previsto — descriptivo, no inferencial

| Campo | Entrada |
|---|---|
| Métrica principal | macro F1 |
| **Media de la CV canónica** | |
| **Los cinco valores individuales por fold** | |
| **Dispersión simple** — el rango, o la desviación típica de esos cinco valores | |

> *"Esperamos que el rendimiento en el test oculto sea, en líneas generales, coherente con la variación observada
> en los cinco folds canónicos de desarrollo, pero esto **no es un intervalo de confianza** ni
> **una garantía probabilística**."*

**El bloqueo no debe contener** un intervalo de confianza, un p-valor, un contraste de hipótesis ni una
probabilidad declarada de que la puntuación oculta caiga en algún intervalo. Esta asignatura no enseña ninguno
de ellos, y el test oculto no se califica por la cercanía numérica.

---

## Reto B — almacenamiento

| Campo | Entrada |
|---|---|
| **Familia de modelos elegida** | |
| **Por qué esta familia** | |
| **Pipeline de preprocesado completo** | |
| **Definición de las características** — con referencia a `features.md` | |
| **Ruta de cada característica** | |
| **Declaración sobre características derivadas**, si aplica | |
| **Hiperparámetros, completos** | |
| **Parámetros de parada** *(si se bloquea un MLP)* | |
| **Representación del objetivo y transformación inversa** | objetivo de modelado `z = log10(latency_ns)`; la columna entregada es `latency_ns = 10 ** ẑ`, en escala física |

### Rendimiento previsto — descriptivo, no inferencial

| Campo | Entrada |
|---|---|
| Métrica principal | `MAE(z)` |
| **Media de la CV canónica** | |
| **Los cinco valores individuales por fold** | |
| **Dispersión simple** | |

> *"Esperamos que el rendimiento en el test oculto sea, en líneas generales, coherente con la variación observada
> en los cinco folds canónicos de desarrollo, pero esto **no es un intervalo de confianza** ni
> **una garantía probabilística**."*

---

## Después del bloqueo

1. Se publican las características del test final.
2. El pipeline congelado se **reajusta con toda la tabla de desarrollo**, reajustando cada
   objeto de preprocesado con esa misma tabla.
3. Las características del test final se **transforman, nunca se usan para reajustar**.
4. Las predicciones del Reto B se **invierten a `latency_ns` físico**.
5. Ambos ficheros se comprueban con `validate_submission.py`, que no lee ningún fichero de objetivos y
   no devuelve ninguna puntuación.
6. Se hace **una** sola entrega por reto. No hay clasificación pública.

## En la defensa

El equipo compara el resultado real en el test oculto con la expectativa descriptiva de arriba y
**explica cualquier diferencia** — una explicación, no un contraste. Se evalúan seis cosas: que el bloqueo
se congeló de verdad primero y está completo; que la entrega no tuvo ningún cambio posterior al bloqueo
ni contacto con ningún objetivo oculto; que la comparación es honesta, también cuando el
resultado es peor; que la diferencia se describe como pequeña o grande **en relación con vuestra propia evidencia
por folds**; que se ofrecen razones plausibles, metodológicas o relacionadas con los datos, sin ajustes
a posteriori; y que las conclusiones, las limitaciones y la recomendación de despliegue se revisan
adecuadamente.

**No se dan ni se quitan puntos porque la puntuación oculta haya salido numéricamente cerca
o lejos de la media de la CV.**
