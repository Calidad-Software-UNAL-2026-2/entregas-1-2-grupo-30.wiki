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

```mermaid
flowchart TD
  P[TextExtract - OCR de Alta Precision]

  P --> G[1. Gestion del proyecto]
  P --> R[2. Requisitos y analisis]
  P --> D[3. Diseno]
  P --> C[4. Construccion por modulos]
  P --> T[5. Pruebas y calidad]
  P --> I[6. Integracion y despliegue]

  G --> G1[1.1 Plan PMP]
  G --> G2[1.2 Seguimiento y control]

  R --> R1[2.1 Actores y necesidades]
  R --> R2[2.2 Requisitos RF/RNF]

  D --> D1[3.1 Arquitectura del pipeline OCR]
  D --> D2[3.2 Modelo de datos]
  D --> D3[3.3 Diseno de interfaz y editor]

  C --> C1[4.1 MOD-01 Carga]
  C --> C2[4.2 MOD-02 Preprocesamiento]
  C --> C3[4.3 MOD-03 Motor OCR]
  C --> C4[4.4 MOD-04 Editor]
  C --> C5[4.5 MOD-05 Exportacion]
  C --> C6[4.6 MOD-06 Administracion]

  T --> T1[5.1 Pruebas de precision con ground truth]
  T --> T2[5.2 Pruebas de rendimiento]
  T --> T3[5.3 Pruebas de usabilidad SUS]

  I --> I1[6.1 Integracion con gestor documental]
  I --> I2[6.2 Despliegue en la nube]
```

> El diagrama está en formato Mermaid (GitHub lo renderiza automáticamente). La relación del EDT con los hitos del cronograma se desarrolla en el Paso 6.
