# Paso 7 — Proceso Crítico 3: Project Assessment and Control (6.3.2)

**Causa raíz que previene:** que una desviación en la **ruta crítica** del cronograma (ACT-01→02→03→04→06→07→08) no se detecte a tiempo y retrase todo el proyecto, incumpliendo la fecha de entrega.

## 1. Caracterización ISO/IEC/IEEE 12207:2017 — Project Assessment and Control process (6.3.2)

**Propósito (cita textual, 6.3.2.1):**
> *"The purpose of the Project Assessment and Control process is to assess if the plans are aligned and feasible; determine the status of the project, technical and process performance; and direct execution to help ensure that the performance is according to plans and schedules, within projected budgets, to satisfy technical objectives."*

La norma añade (cita textual):
> *"Information is provided for management action when significant variances are detected. This process also includes redirecting the project activities and tasks, as appropriate, to correct identified deviations..."*

**Resultados (cita textual, 6.3.2.2):**
> *"a) Performance measures or assessment results are available. [...] e) Deviations in project performance from plans are investigated and analyzed. [...] g) Corrective action is defined and directed, when project achievement is not meeting targets. h) Project replanning is initiated, as necessary. i) Project action to progress (or not) from one scheduled milestone or event to the next is authorized."*

**Actividades (cita textual, 6.3.2.3):**
> *"a) Plan for project assessment and control; b) Assess the project..."*, que incluye *"Assess project and technical status against appropriate plans to determine actual and projected cost, schedule, and performance variances."*

## 2. Áreas y prácticas CMMI que lo representan

- **PMC — Project Monitoring and Control:**
  - SG 1 Monitor the Project Against the Plan (SP 1.1 Monitor Project Planning Parameters; SP 1.5 Monitor Project Milestones).
  - SG 2 Manage Corrective Action to Closure (SP 2.1 Analyze Issues; SP 2.2 Take Corrective Action; SP 2.3 Manage Corrective Action).

## 3. Narrativa de implementación en TextExtract

El proceso se implementa usando el mismo GitHub como tablero de control. Las actividades del cronograma (`[ACT-XX]`) y los Milestones (H1–H6) permiten **medir el avance real contra el plan** (actividad "Assess the project" de la 12207; PMC SP 1.1). Como el proyecto es iterativo, al final de cada incremento hay un punto de control (gate) donde se decide si se avanza al siguiente milestone (resultado i de la norma: autorizar el paso de un hito al siguiente). Si se detecta una desviación en una actividad de la **ruta crítica** (las marcadas con label `ruta-critica`), se investiga y analiza (resultado e), y se define una acción correctiva o un replan (resultados g y h; PMC SG 2). El foco está en la ruta crítica porque es donde cualquier retraso se propaga a toda la fecha de entrega. Así el control no es solo reportar estado, sino "dirigir la ejecución" para mantenerla dentro de plazos, como exige el propósito de la norma.
