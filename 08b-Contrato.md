# Paso 8 — Contrato de Desarrollo de Software

> Contrato entre la consultora de software (el equipo desarrollador de TextExtract) y el cliente (la organización contratante). Las cláusulas se adaptan a los riesgos y al dominio OCR identificados en el proyecto.

## Cláusula 1 — Objeto

El presente contrato tiene por objeto el diseño, desarrollo, pruebas y despliegue de **TextExtract**, una aplicación de software de reconocimiento óptico de caracteres (OCR) que convierte documentos escaneados (JPEG, PNG, PDF) en texto editable, conforme al alcance definido en el PMP ([[04b-Declaracion-Alcance]]).

## Cláusula 2 — Alcance y exclusiones

Se incluye lo definido como *in-scope* en [[04b-Declaracion-Alcance]]: carga, preprocesamiento, reconocimiento OCR, editor con revisión asistida, exportación, almacenamiento y administración. **Se excluye expresamente** (fuera de alcance): reconocimiento de escritura manuscrita, traducción, edición avanzada tipo procesador de texto, firma digital y aplicación móvil nativa. Todo requerimiento fuera de este alcance se tramita como cambio (Cláusula 8).

## Cláusula 3 — Entregables y cronograma

El proveedor entregará los entregables E1–E7 según los hitos H1–H6 del cronograma (Paso 6), con una duración estimada de 6 meses. Las fechas se rigen por la ruta crítica; los retrasos atribuibles al cliente (p. ej. demora en entregar documentos de prueba) extienden los plazos proporcionalmente.

## Cláusula 4 — Niveles de servicio y criterios de aceptación (adaptada al dominio OCR)

El producto se considera aceptado si cumple, verificado contra un conjunto de documentos de referencia (ground truth) acordado:
- **Precisión de reconocimiento ≥ 95%** sobre documentos de calidad media. *(Dado el riesgo RSG-01, el proveedor no garantiza este umbral sobre documentos de calidad inferior a la mínima acordada ni sobre texto manuscrito.)*
- **Tiempo de respuesta < 5 segundos** para documentos de hasta 10 páginas en el entorno de producción acordado.
- **Usabilidad: SUS ≥ 70** en pruebas con usuarios representativos.
- **Disponibilidad: inactividad ≤ 1% mensual.**
- **Corrección de errores (bugs) ≤ 48 horas** desde su reporte válido.

## Cláusula 5 — Confidencialidad y protección de datos (adaptada al dominio)

Dado que TextExtract procesa documentos que pueden contener información sensible de salud y finanzas (riesgo RSG-04), el proveedor se obliga a: cifrar los datos en tránsito y en reposo, controlar el acceso por rol, no almacenar el contenido de los documentos en registros (logs), y permitir el borrado de documentos a solicitud. El incumplimiento de esta cláusula es causal de terminación y de las penalizaciones de la Cláusula 7.

## Cláusula 6 — Propiedad intelectual

El código fuente y el producto TextExtract, una vez pagado en su totalidad, son propiedad del cliente. Las librerías y motores OCR de terceros (RI-01) se rigen por sus respectivas licencias, que el proveedor declarará. El texto digitalizado y los documentos cargados son, en todo momento, propiedad del cliente.

## Cláusula 7 — Garantías y penalizaciones

- El proveedor garantiza el cumplimiento de los niveles de servicio de la Cláusula 4 durante un periodo de garantía de 3 meses tras el despliegue.
- Si la precisión cae por debajo del 95% por causas imputables al proveedor, este debe corregir sin costo hasta alcanzar el umbral.
- El incumplimiento de los plazos de corrección de bugs (> 48 h) genera una penalización acordada por cada incidente.
- La fuga de datos sensibles por negligencia del proveedor faculta al cliente a terminar el contrato y reclamar los perjuicios.

## Cláusula 8 — Gestión de cambios

Todo cambio al alcance se documenta, se estima (impacto en cronograma y costo) y se aprueba por ambas partes antes de ejecutarse, usando el proceso de control del proyecto (6.3.2). Los cambios pueden ajustar precio y plazos.

## Cláusula 9 — Gestión de riesgos compartida

Las partes reconocen los riesgos del Registro de Riesgos (`[RSG-01..05]`). El cliente se compromete a suministrar documentos de prueba representativos y de calidad mínima acordada (mitigación de RSG-01); el proveedor, a implementar las estrategias de mitigación definidas.

## Cláusula 10 — Terminación

El contrato puede terminarse por incumplimiento grave (niveles de servicio, confidencialidad), por mutuo acuerdo, o por fuerza mayor. En caso de terminación anticipada, se liquidan los entregables aceptados hasta la fecha.

---

> **Nota de adaptación al dominio:** las cláusulas 4, 5, 7 y 9 fueron redactadas específicamente a partir de los umbrales oficiales de TextExtract y de los riesgos RSG-01 (precisión) y RSG-04 (confidencialidad), no como cláusulas genéricas de un contrato de software cualquiera.
