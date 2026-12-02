# `roles.md` — la rotación en cinco fases

**Equipo:** Andres, Gonzalo, Fernando, Manuel, Diego · **Miembros:** S1 = Andres, S2 = Gonzalo, S3 = Fernando, S4 = Manuel, S5 = Diego

Se entrega este fichero en **cada** entrega, con la fila de la fase actual marcada.

## Los cinco roles

| Rol | Responsabilidad en una entrega |
|---|---|
| **R1 Responsable de datos y preprocesado** | Carga las tablas del contrato, verifica el esquema, es dueño de `features.md` y se asegura de que cada transformador ajustado se ajusta **dentro** del fold. |
| **R2 Responsable de clasificación** | Es dueño del modelo del Reto A en esta entrega. |
| **R3 Responsable de regresión** | Es dueño del modelo del Reto B en esta entrega. |
| **R4 Responsable de evaluación y validación** | Es dueño del protocolo: las definiciones de los folds canónicos, los invariantes de agrupación, el cálculo de métricas según el contrato de métricas y la tabla de comparación acumulada. **Tiene veto explícito** sobre cualquier evaluación que incumpla el contrato. |
| **R5 Responsable de informes y reproducibilidad** | Es dueño de la narrativa, las figuras, `PROJECT_RANDOM_STATE`, la reejecución de arriba abajo, `AI_USAGE.md` y el memo. |

## La rotación — se rellenan los cinco nombres una vez y no se cambia nunca

| Estudiante | P2 | P3 | P4 | P5 | Integración final y defensa |
|---|---|---|---|---|---|
| S1 = Andres | R1 | R2 | R3 | R4 | **R5** |
| S2 = Gonzalo | R2 | R3 | R4 | R5 | **R1** |
| S3 = Fernando | R3 | R4 | R5 | R1 | **R2** |
| S4 = Manuel | R4 | R5 | R1 | R2 | **R3** |
| S5 = Diego | R5 | R1 | R2 | R3 | **R4** |

Cuatro propiedades de esta tabla son las que la convierten en una rotación y no en un simple turno:

1. en cada una de las cinco fases, los cinco roles los ocupan cinco estudiantes **distintos**;
2. **ningún estudiante repite rol** en las cinco fases;
3. por tanto, cada estudiante es **exactamente una vez** dueño principal de cada uno de los cinco
   ámbitos de responsabilidad;
4. el rol que un estudiante **no** ocupó durante P2–P5 es precisamente el que lidera durante
   la **Integración final y defensa** — así que la quinta rotación la determinan las cuatro primeras
   en lugar de elegirse.

La propiedad 4 es la respuesta del diseño a "cinco personas, cuatro entregas de modelado": el ámbito que
nunca ejecutaste durante el modelado es el que te corresponde cuando el proyecto se integra y se
defiende. Por tanto, cada miembro tiene que entender una parte del pipeline que no construyó
personalmente.

## Lo que no significa ser dueño principal

**No restringe las preguntas.** En la defensa se puede preguntar a cualquier estudiante sobre **cualquier**
parte de cualquiera de los dos sistemas predictivos, independientemente de los roles que haya tenido. A cada estudiante
se le garantiza al menos una pregunta dentro del ámbito que lideró durante la Integración final y
defensa, y al menos una fuera de él.

Un equipo de cuatro o seis lo reasigna el profesor; el instrumento es la tabla, no la
aritmética.

## Esta entrega

| Campo | Valor |
|---|---|
| Entrega | P2 |
| R1 | Andres |
| R2 | Gonzalo |
| R3 | Fernando |
| R4 | Manuel |
| R5 | Diego |
| Qué reasignó el equipo y por qué | No se reasignó nada. |
