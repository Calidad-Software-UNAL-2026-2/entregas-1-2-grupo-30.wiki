# Paso 2 — Requisitos de Interfaz

Son las interacciones de TextExtract con **otros sistemas o servicios** externos (mencionados o inferidos del modelo verbal). No tienen mínimo fijo.

| Código | Interfaz externa | Descripción | Origen |
|---|---|---|---|
| **RI-01** | **Motor OCR** | Si se usa un motor o servicio de OCR de terceros, TextExtract le envía la imagen preprocesada y recibe el texto reconocido con el puntaje de confianza por palabra. Debe definirse el formato de intercambio, los idiomas soportados y los límites de uso. | Descripción del proyecto (algoritmos de OCR) |
| **RI-02** | **Sistema de gestión documental externo** | TextExtract expone/consume una API (REST/JSON) para entregar el texto extraído y sus metadatos al gestor documental del cliente, que los almacena e indexa. | Requisito funcional del enunciado (integración con sistemas de gestión documental) |
| **RI-03** | **Almacenamiento de objetos / base de datos** | Para guardar los documentos originales, el texto extraído y el índice de búsqueda full-text. | Requisito no funcional (disponibilidad, escalabilidad) |
| **RI-04** | **Servicio de autenticación** | Validación de identidad de usuarios y administradores (puede ser un proveedor de identidad externo u OAuth). | Requisito no funcional de seguridad |
| **RI-05** | **Servicio / librería de exportación** | Generación de los formatos de salida: DOCX y PDF buscable (PDF con capa de texto / PDF/A). | Requisito funcional (guardar en formato preferido) |

> Nota: TextExtract es un servicio en la nube (según el modelo verbal), por lo que todas estas interfaces operan sobre HTTPS con cifrado en tránsito.
