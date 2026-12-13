# Entrega 2 · Paso 1 — Selección de Características de Calidad de Producto

Modelo de calidad: **ISO/IEC 25010:2011** (8 características de producto). Se seleccionan las pertinentes al dominio OCR de TextExtract, teniendo en cuenta los RNF, el modelo verbal y su extensión.

| # | Característica (ISO/IEC 25010:2011) | ¿Se incluye? | Justificación |
|---|---|:---:|---|
| 1 | **Adecuación funcional** | ✅ Sí | El valor central es reconocer el texto correctamente. La precisión ≥ 95% (RNF-02) es corrección funcional pura. Sin esto, el producto no sirve. |
| 2 | **Eficiencia de desempeño** | ✅ Sí | Umbral duro de rendimiento: < 5 s por 10 páginas (RNF-01). Comportamiento temporal y uso de recursos del pipeline OCR son críticos. |
| 3 | **Usabilidad** | ✅ Sí | Usuarios sin experiencia técnica; SUS ≥ 70 (RNF-03). El editor con revisión asistida (RNF-06) debe ser fácil de aprender y operar. |
| 4 | **Seguridad** | ✅ Sí | TextExtract procesa documentos sensibles de salud y finanzas (RNF-07, RSG-04). La confidencialidad es una necesidad declarada. |
| 5 | Fiabilidad | ❌ No | Aunque hay un RNF de disponibilidad (RNF-04), en esta entrega se prioriza lo que diferencia al OCR (precisión, velocidad, uso seguro). La disponibilidad se trata como objetivo operativo, no como foco de medición de esta fase. |
| 6 | Mantenibilidad | ❌ No | El RNF-05 (bugs ≤ 48 h) es más un KPI de proceso (Paso 3) que una medida de producto; se aborda allí. |
| 7 | Compatibilidad | ❌ No | No hay un RNF que motive coexistencia/interoperabilidad como foco de calidad; la integración se cubre como requisito de interfaz, no como característica medida. |
| 8 | Portabilidad | ❌ No | El producto es un servicio en la nube con un único entorno objetivo; la portabilidad no es relevante para el valor del producto. |

**Características seleccionadas (4):** Adecuación funcional, Eficiencia de desempeño, Usabilidad y Seguridad.

> La caracterización de cada una y sus medidas (ISO/IEC 25023:2016) se gestionan como issues `[CAR-XX]` (padre) y `[MED-XX]` (hijo), visibles en la vista "Plan de Medición" del Project. Mínimo 3 características y 6 medidas; aquí se desarrollan 4 características con 8 medidas.
