# Paso 7 — Aplicación Normativa: Selección de Procesos Críticos

## Método: principio de Pareto

Se identifican los procesos del ciclo de vida involucrados en la gestión de: (1) los requisitos de calidad no funcionales, (2) los riesgos, y (3) la ruta crítica del cronograma. De ellos se seleccionan, por Pareto (los pocos que explican la mayor parte de los posibles fallos), **tres procesos críticos** que serían la causa raíz más probable de un defecto de calidad, cronograma o riesgo.

## Procesos críticos seleccionados

| # | Proceso crítico (ISO 12207) | ¿Qué fallo previene (causa raíz)? | Conexión |
|---|---|---|---|
| 1 | **Verification (6.4.9)** | Fallo de **calidad**: que el producto no alcance la precisión ≥ 95% ni los demás RNF. Si no se verifica objetivamente, el defecto llega al usuario. | RNF-01, RNF-02, RNF-03; RSG-01 |
| 2 | **Risk Management (6.3.4)** | Fallo por **riesgo no gestionado**: que un riesgo del dominio OCR (calidad de entrada, rendimiento, seguridad) se materialice sin tratamiento. | RSG-01 a RSG-05 |
| 3 | **Project Assessment and Control (6.3.2)** | Fallo de **cronograma**: que una desviación en la ruta crítica no se detecte a tiempo y retrase todo el proyecto. | ACT-01→08 (ruta crítica) |

**Por qué estos tres (justificación Pareto):** el proyecto TextExtract concentra su riesgo de fracaso en tres frentes: no cumplir la precisión (calidad), no manejar los riesgos del OCR, y no terminar a tiempo. Esos tres frentes están gobernados precisamente por Verification, Risk Management y Project Assessment and Control. Controlar bien estos tres procesos cubre la mayor parte de las causas de fallo; el resto de procesos (diseño, implementación, etc.) son importantes pero sus fallos se detectan y corrigen a través de estos tres.

La caracterización detallada de cada proceso (con citas textuales de ISO 12207 y CMMI, y narrativa de implementación) está en:
- [[07c-Proceso-Verification]]
- [[07d-Proceso-Risk-Management]]
- [[07e-Proceso-Project-Assessment-Control]]
