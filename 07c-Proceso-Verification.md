# Paso 7 — Proceso Crítico 1: Verification (6.4.9)

**Causa raíz que previene:** un fallo de calidad, en especial que TextExtract no alcance la precisión ≥ 95% ni los demás requisitos no funcionales (RNF-01, RNF-02, RNF-03) y que el defecto llegue al usuario (ligado a RSG-01).

## 1. Caracterización ISO/IEC/IEEE 12207:2017 — Verification process (6.4.9)

**Propósito (cita textual, 6.4.9.1):**
> *"The purpose of the Verification process is to provide objective evidence that a system or system element fulfils its specified requirements and characteristics."*

La norma precisa su alcance (cita textual, 6.4.9.1):
> *"The Verification process is typically used at key points in a software system's life cycle to demonstrate that the requirements (including functional and non-functional requirements) have been met..."*

Y la distinción clave (cita textual, NOTE 1):
> *"The Verification process determines that the 'product is built right'. The Validation process determines that the 'right product is built'."*

**Resultados (cita textual, 6.4.9.2):**
> *"a) Constraints of verification that influence the requirements, architecture, or design are identified. [...] c) The system or system element is verified. d) Data providing information for corrective actions is reported. e) Objective evidence that the realized system fulfills the requirements, architecture and design is provided. f) Verification results and anomalies are identified. g) Traceability of the verified system elements is established."*

**Actividades (6.4.9.3):** *"a) Prepare for verification"* y las siguientes de ejecución y gestión de resultados de la verificación.

## 2. Áreas y prácticas CMMI que lo representan

- **VER — Verification:**
  - SG 1 Prepare for Verification (SP 1.1 Select Work Products for Verification; SP 1.3 Establish Verification Procedures and Criteria).
  - SG 2 Perform Peer Reviews.
  - SG 3 Verify Selected Work Products (SP 3.2 Analyze Verification Results).
- **SG/GG genéricos:** establecer el proceso, planificarlo y revisar su desempeño.

## 3. Narrativa de implementación en TextExtract

La verificación se implementa como el control central de la precisión. En cada incremento (modelo iterativo), antes de dar por terminado un módulo del pipeline OCR, se ejecuta una **verificación objetiva contra un conjunto de documentos de referencia (ground truth)**: se compara el texto reconocido con el texto correcto y se calcula la tasa de precisión (relación con CER/WER). Si no alcanza el umbral del 95% (su criterio de aceptación), se registra la anomalía y se devuelve a diseño/construcción para ajustar el preprocesamiento o el motor. Se establecen procedimientos y criterios de verificación por tipo de documento (VER SP 1.3), se dejan trazables los resultados en el repositorio (resultado g de la norma: trazabilidad), y los defectos alimentan acciones correctivas (resultado d). Así la "evidencia objetiva" que exige el propósito de la norma se materializa en métricas de precisión medibles, no en opiniones.
