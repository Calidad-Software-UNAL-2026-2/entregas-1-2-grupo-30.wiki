# Paso 3 — Mapa de Procesos y Caracterización

Se seleccionan los procesos del ciclo de vida de la **ISO/IEC/IEEE 12207:2017** pertinentes al alcance de TextExtract y al modelo iterativo-incremental (Paso 4). Para cada uno se documentan **Entradas, Actividades, Salidas y Recursos** (tailoring).

## Selección de procesos (tailoring) y justificación

| Proceso 12207 | Tipo | ¿Por qué se incluye? |
|---|---|---|
| Project Planning (6.3.1) | Estratégico | Define el plan, el alcance, el WBS y el cronograma. Es la base de la Entrega 1 (PMP). |
| Project Assessment and Control (6.3.2) | Estratégico | Controla el avance contra el plan; clave para iterar y detectar desviaciones de precisión/cronograma. |
| Risk Management (6.3.4) | Estratégico/Apoyo | El riesgo principal (precisión < 95%) exige gestión continua de riesgos. |
| Stakeholder Needs and Requirements Definition (6.4.2) | Clave/Misional | Produce las necesidades y requisitos (Paso 2). |
| System/Software Requirements Definition (6.4.3) | Clave/Misional | Convierte necesidades en requisitos funcionales/no funcionales. |
| Design Definition (6.4.5) | Clave/Misional | Diseña el pipeline OCR, el modelo de datos y el editor. |
| Implementation (6.4.7) | Clave/Misional | Construye los módulos (MOD-01 a MOD-06). |
| Verification (6.4.9) | Clave/Misional | Verifica que cada incremento cumple los requisitos (incluida la precisión). |
| Validation (6.4.11) | Clave/Misional | Valida con usuarios reales (pruebas de usabilidad SUS). |
| Configuration Management (6.3.5) | Apoyo | Control de versiones y releases (GitHub). |

**Procesos excluidos y por qué:** procesos de acuerdo (Acquisition/Supply), de organización (Infrastructure, Human Resource, Portfolio) y de operación/disposición (Operation, Maintenance, Disposal) quedan fuera del alcance de esta planeación inicial, que se centra en construir el producto, no en operarlo ni adquirirlo.

## Diagrama del mapa de procesos

```mermaid
flowchart TB
  subgraph EST[Procesos Estrategicos]
    PP[Project Planning 6.3.1]
    PAC[Project Assessment and Control 6.3.2]
    RM[Risk Management 6.3.4]
  end

  subgraph CLAVE[Procesos Clave / Misionales]
    SNR[Stakeholder Needs and Req. 6.4.2]
    SRD[System/Software Req. Definition 6.4.3]
    DD[Design Definition 6.4.5]
    IMP[Implementation 6.4.7]
    VER[Verification 6.4.9]
    VAL[Validation 6.4.11]
  end

  subgraph APOYO[Procesos de Apoyo]
    CM[Configuration Management 6.3.5]
  end

  EST --> CLAVE
  SNR --> SRD --> DD --> IMP --> VER --> VAL
  APOYO -.da soporte a.-> CLAVE
  VER -.retroalimenta.-> DD
```

## Caracterización de los procesos (Entradas / Actividades / Salidas / Recursos)

### Project Planning (6.3.1) — Estratégico
- **Propósito (cita textual):** *"The purpose of the Project Planning process is to produce and coordinate effective and workable plans."*
- **Entradas:** modelo verbal, alcance, necesidades de negocio.
- **Actividades:** Define the project; Plan project and technical management; Activate the project (incluye establecer WBS, cronograma, presupuesto).
- **Salidas:** PMP, WBS/EDT, cronograma, presupuesto.
- **Recursos:** project manager, herramienta de gestión (GitHub Projects), estándares ISO 16326.

### Project Assessment and Control (6.3.2) — Estratégico
- **Entradas:** plan base (PMP), métricas de avance, resultados de verificación.
- **Actividades:** planificar la evaluación y control; evaluar el proyecto contra el plan; aplicar acciones correctivas.
- **Salidas:** informes de estado, acciones correctivas, decisiones de gate entre incrementos.
- **Recursos:** project manager, tableros del Project, KPIs (se definen en la Entrega 2).

### Risk Management (6.3.4) — Estratégico/Apoyo
- **Propósito (cita textual):** *"The purpose of the Risk Management process is to identify, analyze, treat and monitor the risks continually."*
- **Entradas:** alcance, dominio OCR, requisitos de calidad.
- **Actividades:** Plan risk management; Manage the risk profile; Analyze risks; Treat risks; Monitor risks.
- **Salidas:** Registro de Riesgos (issues `[RSG-XX]`), estrategias de respuesta.
- **Recursos:** responsable de riesgos, matriz probabilidad×impacto.

### Stakeholder Needs and Requirements Definition (6.4.2) — Clave
- **Entradas:** modelo verbal y su extensión (Paso 1).
- **Actividades:** identificar actores; definir necesidades de negocio y de interesados.
- **Salidas:** páginas 02b–02d, necesidades documentadas.
- **Recursos:** analista, marco BABOK v3.

### System/Software Requirements Definition (6.4.3) — Clave
- **Entradas:** necesidades de interesados.
- **Actividades:** definir RF y RNF; definir requisitos de interfaz; validarlos.
- **Salidas:** 43 requisitos en issues (RF/RNF), página 02e.
- **Recursos:** analista, formularios de issues de GitHub.

### Design Definition (6.4.5) — Clave
- **Entradas:** requisitos (RF/RNF).
- **Actividades:** diseñar el pipeline OCR (preprocesamiento, motor, post-corrección), el modelo de datos y el editor.
- **Salidas:** documento de arquitectura y diseño.
- **Recursos:** arquitecto de software, motor OCR (Tesseract/PaddleOCR u otro).

### Implementation (6.4.7) — Clave
- **Entradas:** diseño.
- **Actividades:** codificar los módulos; pruebas unitarias; integración continua.
- **Salidas:** módulos MOD-01 a MOD-06 funcionando.
- **Recursos:** desarrolladores, lenguajes (Python/JS), repositorio GitHub.

### Verification (6.4.9) — Clave
- **Entradas:** productos de trabajo de cada incremento.
- **Actividades:** verificar que lo construido cumple los requisitos (incluida precisión ≥ 95% contra un conjunto de referencia).
- **Salidas:** reportes de verificación, defectos detectados.
- **Recursos:** analista de calidad, conjunto de documentos de prueba (ground truth).

### Validation (6.4.11) — Clave
- **Entradas:** producto en entorno de uso.
- **Actividades:** validar con usuarios reales (pruebas de usabilidad SUS ≥ 70).
- **Salidas:** resultados de validación, puntaje SUS.
- **Recursos:** usuarios de prueba, cuestionario SUS.

### Configuration Management (6.3.5) — Apoyo
- **Propósito (cita textual):** *"The purpose of Configuration Management is to manage and control system elements and configurations over the life cycle."*
- **Entradas:** artefactos y código del proyecto.
- **Actividades:** identificar elementos de configuración; establecer líneas base; controlar cambios; gestionar releases.
- **Salidas:** versiones controladas, historial del repositorio.
- **Recursos:** GitHub (ramas, commits, releases), responsable de configuración.

> El documento `docs/mapa-procesos.md` (generado por el workflow de GitHub Actions de flujo único) consolida esta misma información de los procesos clave en el orden del ciclo de vida.
