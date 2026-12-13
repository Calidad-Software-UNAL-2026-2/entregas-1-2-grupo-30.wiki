# Paso 5 — Gestión de Riesgos: Introducción y Tailoring

## Tailoring normativo

### ISO/IEC/IEEE 12207:2017 — Risk Management process (6.3.4)

Se selecciona el proceso **Risk Management (6.3.4)** por ser el que gobierna directamente la identificación y tratamiento de los riesgos del proyecto.

- **Propósito (cita textual, 6.3.4.1):** *"The purpose of the Risk Management process is to identify, analyze, treat and monitor the risks continually."*

- **Resultados (cita textual, 6.3.4.2):**
  > *"a) Risks are identified. b) Risks are analyzed. c) Risk treatment options are identified, prioritized, and selected. d) Appropriate treatment is implemented. e) Risks are evaluated to assess changes in status and progress in treatment."*

- **Actividades (6.3.4.3):** el proceso define cinco actividades que adoptamos:
  > *"a) Plan risk management; b) Manage the risk profile; c) Analyze risks; d) Treat risks; e) Monitor risks."*

### CMMI — Risk Management (RSKM)

El área de proceso **RSKM** del CMMI complementa la 12207 con metas y prácticas específicas:

- **SG 1 Prepare for Risk Management:**
  - SP 1.1 Determine Risk Sources and Categories.
  - SP 1.2 Define Risk Parameters (escalas de probabilidad e impacto, umbrales).
  - SP 1.3 Establish a Risk Management Strategy.
- **SG 2 Identify and Analyze Risks:**
  - SP 2.1 Identify Risks (causa, evento, consecuencia).
  - SP 2.2 Evaluate, Categorize, and Prioritize Risks.
- **SG 3 Mitigate Risks:**
  - SP 3.1 Develop Risk Mitigation Plans.
  - SP 3.2 Implement Risk Mitigation Plans.

## Cómo el equipo aborda la gestión de riesgos

A partir del propósito y las actividades de la 12207, y de las prácticas del CMMI RSKM, el proyecto TextExtract aborda los riesgos así:

1. **Contexto y categorías (12207 "Plan risk management" + RSKM SP 1.1/1.2):** las fuentes de riesgo se centran en lo propio del dominio OCR: calidad del escaneo de entrada, precisión del motor, rendimiento (tiempo < 5 s), seguridad de documentos sensibles y dependencia de motores/servicios externos.
2. **Parámetros (RSKM SP 1.2):** se usa una escala cualitativa de probabilidad (1–5) e impacto (1–5); la severidad es su producto. No se exige análisis cuantitativo (Monte Carlo) en esta entrega.
3. **Identificación y análisis (12207 "Analyze risks" + RSKM SG 2):** cada riesgo se registra con causa, efecto, probabilidad, impacto y responsable.
4. **Tratamiento (12207 "Treat risks" + RSKM SG 3):** a cada riesgo se le asigna una estrategia (evitar/transferir/mitigar/aceptar) y un plan de acción (contingencia o alternativo).
5. **Monitoreo (12207 "Monitor risks"):** el Registro de Riesgos (issues con label `riesgo`) es la línea base; se revisa de forma continua.

El **Registro de Riesgos** vive como issues `[RSG-XX]` con el label `riesgo`, visibles en la vista "Registro de Riesgos" del Project. El campo *Assignee* de cada issue funciona como el responsable del riesgo.

## Resumen de los riesgos identificados

| Código | Riesgo | Prob. | Impacto | Severidad | Estrategia |
|---|---|:---:|:---:|:---:|---|
| RSG-01 | Baja calidad de entrada degrada la precisión < 95% | 4 | 5 | 20 | Mitigar |
| RSG-02 | Layout complejo (tablas/columnas) mal interpretado | 3 | 4 | 12 | Mitigar |
| RSG-03 | Tiempo de procesamiento supera 5 s en 10 páginas | 3 | 4 | 12 | Mitigar |
| RSG-04 | Fuga de documentos sensibles (salud/finanzas) | 2 | 5 | 10 | Evitar/Mitigar |
| RSG-05 | Dependencia de motor OCR de terceros | 3 | 3 | 9 | Mitigar/Transferir |

> El detalle de cada riesgo (causa, efecto, responsable, análisis y plan de acción) está en los issues `[RSG-XX]`.
