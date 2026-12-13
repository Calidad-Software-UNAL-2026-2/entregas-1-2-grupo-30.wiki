# Entrega 2 · Paso 3b — KPI del proceso Verification

## 1. Identificación del proceso

- **Proceso:** Verification (ISO/IEC/IEEE 12207:2017, 6.4.9)
- **Caracterización en la Entrega 1:** [[07c-Proceso-Verification]]
- **Por qué fue crítico:** es la causa raíz de un fallo de **calidad** (que el producto no alcance la precisión ≥ 95%), según [[07a-Aplicacion-Normativa]].

## 2. Objetivo GQM

*"Analizar el proceso de Verificación con el propósito de controlarlo con respecto a su capacidad de detectar defectos de precisión antes del despliegue, desde el punto de vista del analista de calidad, en el contexto del proyecto TextExtract."*

## 3. Preguntas

| # | Pregunta | Origen |
|---|---|---|
| P1 | ¿Se está verificando la precisión contra un conjunto de referencia antes de cerrar cada incremento? | RNF-02 (#43), RSG-01 |
| P2 | ¿Cuántos defectos de precisión se detectan en verificación vs. los que se escapan? | RSG-01 (#51) |
| P3 | ¿Qué tan rápido se corrigen los defectos detectados? | RNF-05 (#46) |

## 4. KPI (miden el proceso, no el producto)

| KPI | Pregunta | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación |
|---|---|---|---|---|---|---|
| **KPI-V1** Cobertura de verificación | P1 | A/B: A = incrementos verificados contra ground truth; B = incrementos entregados. Fuente: registros de verificación. | Razón | 100% | < 90% | Si no se verifica cada incremento, el defecto de precisión llega al final; por eso la meta es total. |
| **KPI-V2** Eficacia de detección de defectos | P2 | A/(A+B): A = defectos de precisión hallados en verificación; B = defectos hallados después (escapados). Fuente: reportes de defectos. | Razón | ≥ 90% | < 75% | Mide qué tan bien atrapa defectos el proceso antes de que lleguen al usuario. |
| **KPI-V3** Tiempo de corrección de defectos | P3 | Tiempo medio (horas) desde que se reporta un defecto hasta que se corrige y re-verifica. Fuente: fechas de los issues. | Razón | ≤ 48 h | > 48 h | Alineado con el RNF-05 (bugs ≤ 48 h); un proceso lento acumula deuda. |

> KPI-V1, V2 y V3 miden **cómo trabaja el equipo** (si verifica, qué tanto detecta, qué tan rápido corrige), no el valor de precisión del producto (eso es la medida MED-01 del Paso 1).
