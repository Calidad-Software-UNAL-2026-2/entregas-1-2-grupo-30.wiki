# Paso 7 — Proceso Crítico 2: Risk Management (6.3.4)

**Causa raíz que previene:** que un riesgo propio del dominio OCR (baja calidad de entrada, layout complejo, rendimiento, seguridad, dependencia de terceros) se materialice sin un tratamiento planeado y haga fracasar la calidad o el cronograma (RSG-01 a RSG-05).

## 1. Caracterización ISO/IEC/IEEE 12207:2017 — Risk Management process (6.3.4)

**Propósito (cita textual, 6.3.4.1):**
> *"The purpose of the Risk Management process is to identify, analyze, treat and monitor the risks continually."*

**Resultados (cita textual, 6.3.4.2):**
> *"a) Risks are identified. b) Risks are analyzed. c) Risk treatment options are identified, prioritized, and selected. d) Appropriate treatment is implemented. e) Risks are evaluated to assess changes in status and progress in treatment."*

**Actividades (cita textual, 6.3.4.3):**
> *"a) Plan risk management; b) Manage the risk profile; c) Analyze risks; d) Treat risks; e) Monitor risks."*

Dentro de "Analyze risks", la norma exige (cita textual):
> *"Estimate the likelihood of occurrence and consequences of each identified risk"* y *"Evaluate each risk against its risk thresholds."*

## 2. Áreas y prácticas CMMI que lo representan

- **RSKM — Risk Management:**
  - SG 1 Prepare for Risk Management (SP 1.1 Determine Risk Sources and Categories; SP 1.2 Define Risk Parameters; SP 1.3 Establish a Risk Management Strategy).
  - SG 2 Identify and Analyze Risks (SP 2.1 Identify Risks; SP 2.2 Evaluate, Categorize, and Prioritize Risks).
  - SG 3 Mitigate Risks (SP 3.1 Develop Risk Mitigation Plans; SP 3.2 Implement Risk Mitigation Plans).

## 3. Narrativa de implementación en TextExtract

El proceso se implementa con el **Registro de Riesgos** (issues `[RSG-XX]`, label `riesgo`) como línea base viva. Siguiendo la actividad "Plan risk management" de la 12207 y RSKM SP 1.1/1.2, se definieron las fuentes de riesgo del dominio OCR y una escala cualitativa probabilidad×impacto. Cada riesgo se analizó estimando su probabilidad y consecuencia (actividad "Analyze risks") y se evaluó contra su umbral: el RSG-01 (precisión) quedó como el de mayor severidad (20), lo que justifica la verificación reforzada del Paso 7-Proceso 1. A cada riesgo se le asignó una estrategia de tratamiento (mitigar/evitar/transferir) y un plan de acción (actividad "Treat risks"), y el registro se monitorea de forma continua (actividad "Monitor risks"). El responsable de cada riesgo es el *Assignee* del issue. Así el proceso no es un documento estático sino un control continuo, como pide el propósito de la norma ("continually").
