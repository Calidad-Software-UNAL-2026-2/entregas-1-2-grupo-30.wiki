# Entrega 2 · Paso 5 — Prácticas de Mejora Continua

Se seleccionan **tres (3) prácticas** que el equipo aplicará de forma continua, con al menos una técnica y una de gestión. Cada una se elige porque impacta al menos un KPI del Paso 3. Fuentes: lo visto en clase y las prácticas del CMMI.

| # | Práctica | Naturaleza | Cómo se aplica en TextExtract | Proceso del mapa que refuerza | KPI que impacta |
|---|---|---|---|---|---|
| 1 | **Conjunto de regresión de precisión (ground truth versionado)** | Técnica | Mantener un conjunto de documentos de referencia (con su texto correcto) que crece con cada caso difícil encontrado, y correrlo automáticamente cada vez que se cambia el motor o el preprocesamiento. Deriva del ciclo PDCA (Paso 4). | Verification (6.4.9) | KPI-V1, KPI-V2 |
| 2 | **Revisión cruzada de los artefactos y del código** | Técnica | Aunque el proyecto es individual, cada artefacto se revisa en una segunda pasada en un momento distinto (checklist de revisión), dejando evidencia en commits/issues. Simula la revisión por pares del CMMI (VER SG 2 Perform Peer Reviews). | Verification (6.4.9) | KPI-V2, KPI-V3 |
| 3 | **Revisión de hito (gate) y retrospectiva corta** | Gestión | Al cierre de cada hito (H1–H6) se mide el avance contra el plan, se revisan los riesgos y se anota qué mejorar para el siguiente incremento. Alinea con PMC (control) y RSKM (monitoreo). | Project Assessment and Control (6.3.2); Risk Management (6.3.4) | KPI-C1, KPI-C2, KPI-R1 |

## Justificación

- **Práctica 1** ataca directamente la causa raíz hallada en el PDCA (Paso 4): un conjunto de prueba pobre dejaba escapar defectos. Convertirlo en una práctica permanente evita que el problema vuelva.
- **Práctica 2** compensa el mayor riesgo de trabajar solo (no tener quién revise): la revisión cruzada diferida y el checklist aportan una segunda mirada.
- **Práctica 3** mantiene vivo el control del proyecto y de los riesgos entre incrementos, que es donde el modelo iterativo puede descuidarse.

> Al menos una práctica es técnica (1 y 2) y al menos una es de gestión (3), como exige la rúbrica. Las tres están ligadas a KPIs concretos del Paso 3.
