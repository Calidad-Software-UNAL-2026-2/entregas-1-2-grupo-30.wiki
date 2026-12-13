# Paso 2 — Actores

Los actores son las personas o sistemas que interactúan con TextExtract. Salen del modelo verbal y de la extensión del Paso 1.

| Actor | Tipo | Qué hace con el sistema |
|---|---|---|
| **Usuario final / Digitalizador** | Persona | Carga documentos escaneados (JPEG, PNG, PDF), revisa y corrige el texto extraído con la ayuda del resaltado por confianza, y lo exporta en el formato que necesita. Es el actor principal. |
| **Administrador del sistema** | Persona | Configura los parámetros del OCR (idioma, motor, umbral de confianza), gestiona usuarios y roles, y consulta los informes de rendimiento (tasa de éxito del reconocimiento). |
| **Organización cliente** (educación, salud, finanzas, biblioteca) | Interesado de negocio | No usa el sistema día a día, pero es quien necesita digitalizar grandes volúmenes de documentos cumpliendo normativas de gestión documental y accesibilidad. Paga y define el porqué del proyecto. |
| **Analista de calidad / Soporte** | Persona | Revisa las métricas de precisión, atiende la corrección de errores (bugs) dentro del plazo de 48 horas y vela por la mantenibilidad del sistema. |
| **Sistema de gestión documental externo** | Sistema | Recibe el texto extraído y sus metadatos a través de una integración (API) para almacenarlos y permitir búsquedas en el repositorio documental del cliente. |
| **Motor OCR** | Sistema | Componente (propio o de un tercero) que hace el reconocimiento de caracteres y entrega el texto con su puntaje de confianza. |
