# Entrega 2 · Paso 3d — KPI del proceso Project Assessment and Control

## 1. Identificación del proceso

- **Proceso:** Project Assessment and Control (ISO/IEC/IEEE 12207:2017, 6.3.2)
- **Caracterización en la Entrega 1:** [[07e-Proceso-Project-Assessment-Control]]
- **Por qué fue crítico:** causa raíz de un fallo de **cronograma** (una desviación en la ruta crítica que no se detecta a tiempo), según [[07a-Aplicacion-Normativa]].

## 2. Objetivo GQM

*"Analizar el proceso de Evaluación y Control del Proyecto con el propósito de controlarlo con respecto a la detección oportuna de desviaciones de cronograma, desde el punto de vista del líder de proyecto, en el contexto del proyecto TextExtract."*

## 3. Preguntas

| # | Pregunta | Origen |
|---|---|---|
| P1 | ¿Qué tanto se desvía el avance real respecto al cronograma planeado? | ACT-01..08 (ruta crítica) |
| P2 | ¿Se detectan las desviaciones de la ruta crítica a tiempo (en el punto de control del hito)? | ACT ruta-crítica (#56,57,58,59,61,62,63) |
| P3 | ¿Las acciones correctivas definidas se cierran? | Proceso 6.3.2 (corrective action) |

## 4. KPI (miden el proceso, no el producto)

| KPI | Pregunta | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación |
|---|---|---|---|---|---|---|
| **KPI-C1** Desviación del cronograma (SPI aproximado) | P1 | Avance real / avance planeado al corte de cada hito (H1–H6). Fuente: fechas de cierre de actividades vs. plan. | Razón | ≥ 0.95 | < 0.85 | Mide si el proyecto va a tiempo; por debajo de 0.85 hay retraso serio. |
| **KPI-C2** Oportunidad de detección | P2 | A/B: A = desviaciones de ruta crítica detectadas en su punto de control (gate del hito); B = total de desviaciones ocurridas. Fuente: actas de revisión de hito. | Razón | 100% | < 80% | Detectar tarde una desviación crítica propaga el retraso a toda la entrega. |
| **KPI-C3** Cierre de acciones correctivas | P3 | A/B: A = acciones correctivas cerradas; B = acciones correctivas abiertas. Fuente: seguimiento de acciones. | Razón | ≥ 90% | < 70% | Definir correcciones sin cerrarlas deja el control incompleto (6.3.2: "manage corrective action to closure"). |

> Estos KPI miden el **control del proyecto** (si se mide el avance, si se detectan desviaciones a tiempo, si se cierran las correcciones), no la duración del producto en sí.
