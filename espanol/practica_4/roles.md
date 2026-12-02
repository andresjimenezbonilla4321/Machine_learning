# `roles.md` — rotación en cinco fases

**Miembros del equipo:** Andres, Gonzalo, Fernando, Manuel, Diego

| Estudiante | P2 | P3 | P4 | P5 | Integración final y defensa |
|---|---|---|---|---|---|
| S1 = Andres | R1 | R2 | **R3** | R4 | R5 |
| S2 = Gonzalo | R2 | R3 | **R4** | R5 | R1 |
| S3 = Fernando | R3 | R4 | **R5** | R1 | R2 |
| S4 = Manuel | R4 | R5 | **R1** | R2 | R3 |
| S5 = Diego | R5 | R1 | **R2** | R3 | R4 |

## Responsables en la Práctica 2

| Rol | Responsable | Responsabilidad en la Práctica 2 |
|---|---|---|
| R1 — Responsable de datos y preprocesado | Andres | contrato de datos, esquema, `features.md`, preprocesado ajustado dentro de los folds |
| R2 — Responsable de clasificación | Gonzalo | baseline del Reto A, KNN, métricas, matriz de confusión, análisis de ransomware |
| R3 — Responsable de regresión | Fernando | baseline del Reto B, KNN, representación del objetivo, métricas e inversión a escala física |
| R4 — Responsable de evaluación y validación | Manuel | protocolos agrupados, invariantes, folds canónicos, métricas y validez de las comparaciones |
| R5 — Responsable de informes y reproducibilidad | Diego | narrativa, figuras, random state, ejecución de arriba abajo, declaración de IA y memo del protocolo |

En esta versión no se reasignó ninguna responsabilidad. Ser responsable principal no limita las preguntas de la defensa: cada miembro del equipo debe entender los pipelines de ambos retos.

## Responsables en la Práctica 3

| Rol | Responsable | Responsabilidad en la Práctica 3 |
|---|---|---|
| R1 — Responsable de datos y preprocesado | Diego | contrato de datos congelado, niveles de referencia declarados, política para niveles no vistos, `features.md`, preprocesado dentro de los folds |
| R2 — Responsable de clasificación | Andres | regresión logística multinomial del Reto A, conjunto de métricas, puente de parametrización e interpretación de odds ratios |
| R3 — Responsable de regresión | Gonzalo | regresión lineal sin regularizar del Reto B, comparación L1/L2 e interpretación en escala física |
| R4 — Responsable de evaluación y validación | Fernando | cumplimiento de los folds canónicos, comparaciones pareadas P2–P3, integridad de `comparativa.csv` y afirmaciones de las comparaciones |
| R5 — Responsable de informes y reproducibilidad | Manuel | interpretación en Markdown, figuras, comprobaciones de random state/reejecución y declaración acumulativa de IA |

La responsabilidad principal sigue la rotación declarada y no limita las preguntas de la defensa: cada miembro del equipo debe entender los pipelines de ambos retos.

## Responsables en la Práctica 4 — 2026-11-22

| Rol | Responsable | Responsabilidad en la Práctica 4 |
|---|---|---|
| R1 — Responsable de datos y preprocesado | Manuel | Conservar la base predictiva congelada, verificar esquemas y codificaciones categóricas, garantizar transformaciones ajustadas solo con entrenamiento y actualizar `features.md`. |
| R2 — Responsable de clasificación | Diego | Clasificador de árbol de decisión de Cyber (P4.1), búsqueda en rejilla independiente, métricas de clasificación en folds canónicos y matriz de confusión con nombres de clase. |
| R3 — Responsable de regresión | Andres | Regresor de árbol de decisión de Storage (P4.3), rejilla independiente, cálculos de error con el objetivo logarítmico y en escala física. |
| R4 — Responsable de evaluación y validación | Gonzalo | Verificar los invariantes de grupo canónicos, los diagnósticos de complejidad y poda de P4.2 y las comparaciones pareadas con P2 y P3. |
| R5 — Responsable de informes y reproducibilidad | Fernando | Revisar las reglas e importancias de P4.4, las celdas de interpretación, las respuestas de comparación, la presentación en inglés y las comprobaciones de reproducibilidad. |

La tabla de responsables de P4 sigue la rotación de roles declarada. Todos los miembros del equipo son responsables de entender ambos retos en la defensa individual.
