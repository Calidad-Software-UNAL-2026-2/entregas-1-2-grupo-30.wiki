# Paso 4 — Declaración de Alcance, EDT y Entregables

## Objetivos del proyecto

- **Objetivo general:** desarrollar TextExtract, una aplicación de software que convierte documentos escaneados (JPEG, PNG, PDF) en texto editable mediante OCR de alta precisión, facilitando la digitalización documental en educación, salud y finanzas.
- **Objetivos específicos:**
  1. Alcanzar una precisión de reconocimiento ≥ 95% sobre documentos de calidad media.
  2. Procesar documentos de hasta 10 páginas en menos de 5 segundos.
  3. Ofrecer una interfaz usable (SUS ≥ 70) con revisión asistida por nivel de confianza.
  4. Garantizar disponibilidad (inactividad ≤ 1% mensual) y seguridad de documentos sensibles.

## Restricciones

- **De gestión:** el proyecto se planifica a 6 meses (según el modelo verbal). Para efectos académicos se desarrolla de forma individual.
- **Tecnológicas:** servicio en la nube; dependencia de un motor OCR (propio o de terceros); formatos de entrada limitados a JPEG, PNG y PDF.
- **Normativas:** cumplimiento de protección de datos para documentos de salud y finanzas (cifrado, control de acceso).

## Qué entra en el alcance (In-Scope)

- Carga de documentos escaneados en JPEG, PNG y PDF (incluido multipágina).
- Preprocesamiento de imagen (deskew, binarización, reducción de ruido, orientación).
- Reconocimiento OCR con puntaje de confianza por palabra y detección de idioma/layout.
- Editor de corrección con revisión asistida por confianza (resaltado y navegación).
- Exportación a TXT, DOCX y PDF buscable; almacenamiento, versiones y búsqueda full-text.
- Administración: configuración del OCR, gestión de usuarios/roles e informes de rendimiento.
- Integración vía API con un sistema de gestión documental externo.

## Qué NO entra en el alcance (Out-of-Scope)

- Reconocimiento de **escritura manuscrita** (solo texto impreso/mecanografiado).
- **Traducción** del texto a otros idiomas.
- Edición avanzada de documentos tipo procesador de texto (solo corrección del texto extraído).
- Firma digital o validación legal de los documentos.
- Aplicación móvil nativa (el alcance es la aplicación web en la nube).

> Los criterios de aceptación quedan cubiertos por los requisitos no funcionales (umbrales oficiales) y las necesidades de negocio; las exclusiones son las listadas arriba.

## Entregables principales

| Entregable | Descripción |
|---|---|
| E1. Especificación de requisitos | Actores, necesidades y 43 requisitos (RF/RNF) en issues |
| E2. Módulo de carga e ingesta | MOD-01 funcionando |
| E3. Módulo de preprocesamiento + motor OCR | MOD-02 y MOD-03 (núcleo de precisión) |
| E4. Módulo de editor y corrección | MOD-04 con revisión asistida |
| E5. Módulo de exportación y almacenamiento | MOD-05 |
| E6. Módulo de administración e informes | MOD-06 |
| E7. Integración y despliegue en la nube | Puesta en producción |

## EDT / WBS (Estructura de Desglose del Trabajo)

El trabajo se organiza en una rama transversal (gestión) y **tres incrementos** alineados con el modelo de ciclo de vida iterativo e incremental ([[04c-Modelo-Ciclo-Vida]]). Cada incremento es un producto usable que suma valor, e incluye su propia construcción y sus pruebas:

- **Incremento 1 — Núcleo OCR usable:** carga, preprocesamiento y motor OCR (MOD-01, MOD-02, MOD-03). Es el incremento más pesado porque contiene la precisión (≥ 95%).
- **Incremento 2 — Edición y corrección:** editor con revisión asistida por confianza (MOD-04).
- **Incremento 3 — Exportación y administración:** exportación/almacenamiento, administración e informes (MOD-05, MOD-06), más la integración con el gestor documental y el despliegue final en la nube.

```mermaid
flowchart TD
  P[TextExtract - OCR de Alta Precision]

  P --> G[1. Gestion del proyecto]
  P --> R[2. Requisitos y analisis]
  P --> D[3. Diseno]
  P --> I1[4. Incremento 1 - Nucleo OCR usable]
  P --> I2[5. Incremento 2 - Edicion y correccion]
  P --> I3[6. Incremento 3 - Exportacion y administracion]

  G --> G1[1.1 Plan PMP]
  G --> G2[1.2 Seguimiento y control]

  R --> R1[2.1 Actores y necesidades]
  R --> R2[2.2 Requisitos RF/RNF]

  D --> D1[3.1 Arquitectura del pipeline OCR]
  D --> D2[3.2 Modelo de datos]
  D --> D3[3.3 Diseno de interfaz y editor]

  I1 --> A1[4.1 MOD-01 Carga e ingesta]
  I1 --> A2[4.2 MOD-02 Preprocesamiento]
  I1 --> A3[4.3 MOD-03 Motor OCR]
  I1 --> A4[4.4 Pruebas de precision del Incremento 1]

  I2 --> B1[5.1 MOD-04 Editor y correccion]
  I2 --> B2[5.2 Pruebas de usabilidad SUS del Incremento 2]

  I3 --> C1[6.1 MOD-05 Exportacion y almacenamiento]
  I3 --> C2[6.2 MOD-06 Administracion e informes]
  I3 --> C3[6.3 Integracion con gestor documental]
  I3 --> C4[6.4 Pruebas de rendimiento y despliegue en la nube]
```

> El diagrama está en formato Mermaid (GitHub lo renderiza automáticamente). Cada incremento del EDT se descompone en actividades con estimación PERT y fechas en el Paso 6 (issues `[ACT-XX]` + vista Roadmap).
