# Entrega 2 · Paso 3c — KPI del proceso Risk Management

## 1. Identificación del proceso

- **Proceso:** Risk Management (ISO/IEC/IEEE 12207:2017, 6.3.4)
- **Caracterización en la Entrega 1:** [[07d-Proceso-Risk-Management]]
- **Por qué fue crítico:** causa raíz de un fallo por **riesgo no gestionado** del dominio OCR, según [[07a-Aplicacion-Normativa]].

## 2. Objetivo GQM

*"Analizar el proceso de Gestión de Riesgos con el propósito de controlarlo con respecto a la vigencia y el tratamiento de los riesgos, desde el punto de vista del responsable de riesgos, en el contexto del proyecto TextExtract."*

## 3. Preguntas

| # | Pregunta | Origen |
|---|---|---|
| P1 | ¿Se están revisando los riesgos con la periodicidad definida? | RSG-01..05 |
| P2 | ¿Qué proporción de los riesgos altos tiene un plan de acción activo? | RSG-01 (#51), RSG-04 (#54) |
| P3 | ¿Cuántos problemas ocurrieron sin haber estado registrados como riesgo? | Proceso 6.3.4 (identificación continua) |

## 4. KPI (miden el proceso, no el producto)

| KPI | Pregunta | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación |
|---|---|---|---|---|---|---|
| **KPI-R1** Frecuencia de revisión del registro | P1 | Número de revisiones del Registro de Riesgos por mes. Fuente: historial de cambios de los issues de riesgo. | Razón | ≥ 2 / mes | < 1 / mes | La norma exige monitoreo continuo; revisar poco deja riesgos desactualizados. |
| **KPI-R2** Cobertura de planes de mitigación | P2 | A/B: A = riesgos de severidad alta con plan de acción documentado y asignado; B = total de riesgos altos. Fuente: issues de riesgo. | Razón | 100% | < 100% | Un riesgo alto sin plan es la causa directa de que se materialice sin control. |
| **KPI-R3** Riesgos no anticipados | P3 | Número de incidentes ocurridos que no estaban en el registro de riesgos, por iteración. Fuente: bitácora de incidentes. | Razón | 0 | ≥ 2 | Mide la calidad de la identificación; muchos imprevistos = identificación pobre. |

> Estos KPI miden la **gestión** del riesgo (si se revisa, si se planifica, si se anticipa), no si un riesgo técnico concreto ocurrió.
