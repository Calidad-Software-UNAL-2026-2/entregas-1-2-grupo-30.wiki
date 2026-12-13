# Entrega 2 · Paso 2 — Calidad en Uso

La calidad en uso (ISO/IEC 25010:2011) es el efecto que TextExtract tiene en las personas que lo usan, en un contexto concreto. Se define para un usuario, una tarea y un contexto. Las medidas son de la **ISO/IEC 25022:2016**.

## Escenarios de uso

| Escenario | Actor | Tarea | Condiciones (dispositivo, entorno, restricciones) |
|---|---|---|---|
| **ESC-1** | Usuario final / Digitalizador | Digitalizar un lote de 10 facturas escaneadas y obtener su texto | PC de oficina, navegador web, documentos de calidad media, horario laboral |
| **ESC-2** | Usuario final | Corregir el texto extraído usando la revisión asistida por confianza | PC de oficina, documento ya procesado con palabras de baja confianza resaltadas |
| **ESC-3** | Administrador | Configurar idioma/umbral y revisar el informe de tasa de éxito | PC de oficina, panel de administración, acceso con rol de admin |

## Selección de características de calidad en uso

De las 5 características de calidad en uso de la ISO/IEC 25010:2011, se seleccionan 3:

| Característica | ¿Se incluye? | Justificación |
|---|:---:|---|
| **Efectividad** | ✅ Sí | Lo esencial es que el usuario logre el texto correcto del documento (ligado a la precisión). |
| **Eficiencia** | ✅ Sí | El valor del producto es ahorrar tiempo; medir el esfuerzo/tiempo de corrección es central (RNF-06). |
| **Satisfacción** | ✅ Sí | Usuarios sin experiencia; la satisfacción se mide con SUS ≥ 70 (RNF-03). |
| Ausencia de riesgo | ❌ No | Relevante por los datos sensibles, pero la confidencialidad se mide mejor como calidad de producto (CAR-04); aquí no se prioriza. |
| Cobertura del contexto | ❌ No | El contexto de uso es acotado (oficina, web); no hay variedad de contextos que justifique medirla en esta fase. |

## Plan de medición de calidad en uso (ISO/IEC 25022:2016)

| Medida | Característica | Escenario | Objetivo GQM | Métrica (definición operativa) | Umbral | Características de producto que la influyen |
|---|---|---|---|---|---|---|
| **MU-1** Tasa de tareas completadas | Efectividad | ESC-1 | Analizar TextExtract respecto a la efectividad, desde el punto de vista del usuario final, en el contexto de digitalizar un lote | A/B: A = documentos del lote digitalizados con texto correcto; B = total del lote. Fuente: sesión de prueba. | ≥ 95% | Adecuación funcional (CAR-01) |
| **MU-2** Tiempo de la tarea de corrección | Eficiencia | ESC-2 | Analizar el editor respecto a la eficiencia, desde el punto de vista del usuario final, en el contexto de corregir un documento | Tiempo (min) en corregir un documento de 10 páginas con revisión asistida, comparado con la revisión manual. Fuente: cronómetro en prueba. | ≥ 40% menos que manual | Usabilidad (CAR-03), Adecuación funcional (CAR-01) |
| **MU-3** Satisfacción (SUS) | Satisfacción | ESC-2 | Analizar TextExtract respecto a la satisfacción, desde el punto de vista del usuario final, en el contexto del uso general | Puntaje SUS (0-100) promedio de los usuarios de prueba. Fuente: cuestionario SUS. | ≥ 70 | Usabilidad (CAR-03) |

> Nota: la calidad de producto (Paso 1) influye en la calidad en uso pero no la garantiza. Por ejemplo, un OCR muy preciso (CAR-01) ayuda a la efectividad (MU-1), pero si el editor es confuso la eficiencia (MU-2) puede fallar igual.
