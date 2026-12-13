# Paso 8 — Plan de Gestión del Proyecto (PMP)

> Documento consolidado según la estructura de la **ISO/IEC/IEEE 16326:2009**. Sintetiza el contenido de los Pasos 1–7 y enlaza al detalle solo como referencia. No es una lista de enlaces: cada sección tiene redacción propia y declara sus brechas.

## Historial de revisiones

| Versión | Fecha | Secciones que cambiaron | Por qué |
|---|---|---|---|
| 1.0 | Cierre Entrega 1 | Versión inicial completa | Entrega 1 (PMP + Contrato) |
| 2.0 | Cierre Entrega 2 | 6 (control: se agregan KPIs), 8.2 (verificación: nuevo procedimiento de conjunto de prueba) | Entrega 2 (plan de calidad): incorpora medidas de producto/uso, KPIs de proceso, el ciclo PDCA y las prácticas de mejora continua |

---

## 1. Resumen y visión general del proyecto

**1.1 Propósito, alcance y objetivos.** TextExtract es una aplicación OCR de alta precisión que convierte documentos escaneados (JPEG, PNG, PDF) en texto editable, para educación, salud y finanzas. Objetivo: precisión ≥ 95%, respuesta < 5 s por 10 páginas, usabilidad SUS ≥ 70, inactividad ≤ 1% mensual, corrección de bugs ≤ 48 h. Alcance detallado en [[04b-Declaracion-Alcance]].

**1.2 Entregables e hitos.** Siete entregables (E1–E7) y seis hitos (H1–H6), del cronograma del Paso 6. El EDT está en [[04b-Declaracion-Alcance]].

**1.3 Evolución y control de cambios del PMP.** El PMP es un documento vivo; los cambios se registran en la tabla de historial de revisiones de arriba y se rastrean por el historial de la wiki. En la Entrega 2 se agrega la versión 2.0.

## 2. Referencias normativas

ISO/IEC/IEEE 12207:2017 (procesos del ciclo de vida); CMMI-DEV (RSKM, PP, PMC, VER, VAL); BABOK v3 (requisitos); ISO/IEC/IEEE 16326:2009 (estructura del PMP). Para la Entrega 2: ISO/IEC 25010:2011, 25022:2016, 25023:2016.

## 3. Definiciones, siglas y abreviaturas

OCR (reconocimiento óptico de caracteres), CER/WER (tasa de error por carácter/palabra), DPI (puntos por pulgada), RF/RNF (requisito funcional/no funcional), EDT/WBS (estructura de desglose del trabajo), FPA (análisis de puntos de función), PERT/CPM (técnicas de cronograma), SUS (System Usability Scale), PMP (plan de gestión del proyecto).

## 4. Contexto del proyecto y enfoque técnico

**4.1 Modelo de ciclo de vida:** iterativo e incremental, justificado en [[04c-Modelo-Ciclo-Vida]] (permite afinar la precisión por iteraciones).

**4.2 Infraestructura y ambientes:** servicio en la nube; ambientes de desarrollo, pruebas y producción.

**4.3 Métodos, herramientas y lenguajes:** Python/JS, motor OCR (Tesseract/PaddleOCR u otro), base de datos, GitHub (wiki, issues, Projects, Actions).

**4.4 Plan de aceptación del producto:** se acepta si cumple precisión ≥ 95%, < 5 s/10 páginas, SUS ≥ 70, inactividad ≤ 1% mensual. Se verifica contra un conjunto de referencia (ground truth) y pruebas con usuarios.

**4.5 Organización, roles y responsabilidades:** proyecto desarrollado de forma **individual** (grupo 30 = 1 integrante: jgrajalesa), que asume todos los roles (gestión, desarrollo, calidad). Ver [[Home]].

## 5. Planificación del proyecto

**5.1 EDT/WBS:** en [[04b-Declaracion-Alcance]].
**5.2 Cronograma, hitos, ruta crítica:** actividades `[ACT-01]`..`[ACT-08]`, Milestones H1–H6, con PERT y ruta crítica. Duración ≈ 134 días.
**5.3 Recursos y presupuesto:** ≈ COP 65 millones con reservas de contingencia (15%) y de gestión (8%); curva S en [[06b-Presupuesto-Curva-S]].

## 6. Monitoreo, control y cierre

Seguimiento con el proceso Project Assessment and Control (6.3.2), caracterizado en [[07e-Proceso-Project-Assessment-Control]]. Se controla el avance de la ruta crítica y se autoriza el paso entre hitos (gates). **(v2.0)** El control se ejerce con los KPIs definidos en la Entrega 2: Verification ([[E2-03b-KPI-Verification]]), Risk Management ([[E2-03c-KPI-Risk-Management]]) y Assessment-Control ([[E2-03d-KPI-Project-Assessment-Control]]); las desviaciones activan el ciclo PDCA ([[E2-04a-Ciclo-PDCA]]).

## 7. Entrega y despliegue del producto

Despliegue incremental en la nube (hito H6). Integración con el gestor documental externo vía API (RI-02).

## 8. Planes de procesos de soporte

**8.1 Plan de gestión de riesgos:** proceso Risk Management (6.3.4), registro de riesgos `[RSG-01..05]`, detalle en [[05a-Intro-Gestion-Riesgos]] y [[07d-Proceso-Risk-Management]].
**8.2 Plan de aseguramiento de calidad, verificación y validación:** proceso Verification (6.4.9) en [[07c-Proceso-Verification]]; validación con SUS. **(v2.0)** El plan de calidad completo es la Entrega 2: medidas de producto (ISO 25023, [[E2-01a-Seleccion-Caracteristicas]]), calidad en uso (ISO 25022, [[E2-02a-Calidad-En-Uso]]), KPIs de proceso (Paso 3), ciclo PDCA ([[E2-04a-Ciclo-PDCA]]) y prácticas de mejora continua ([[E2-05a-Practicas-Mejora-Continua]]). Como resultado del PDCA, el procedimiento de verificación ahora exige un conjunto de prueba representativo (con documentos de baja calidad y tablas).
**8.3 Plan de gestión de configuración:** basado en Configuration Management (6.3.5), implementado con GitHub (ramas, commits trazables, releases).

## 9. Planes adicionales y brechas (gap analysis)

Brechas declaradas respecto a la norma, por el carácter académico e individual del proyecto:
- No se desarrollan los procesos de acuerdo (Acquisition/Supply) ni de organización (fuera de alcance, Paso 3).
- El análisis de riesgos es cualitativo; no se incluye análisis cuantitativo (Monte Carlo), según lo permite la rúbrica.
- Los roles del equipo recaen en una sola persona; no hay segregación de funciones real.
- El producto no está construido: este PMP planifica, no ejecuta; las mediciones reales corresponden a fases posteriores.
