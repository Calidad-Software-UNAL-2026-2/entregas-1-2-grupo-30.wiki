# Paso 4 — Modelo de Ciclo de Vida del Proyecto

## Modelo elegido: Iterativo e Incremental

Para TextExtract se adopta un modelo de ciclo de vida **iterativo e incremental**.

- **Incremental:** el sistema se entrega por partes (incrementos) que agregan valor usable. Primer incremento: carga + OCR básico. Segundo: editor y corrección. Tercero: exportación, almacenamiento y administración. Cada incremento es un producto que ya funciona.
- **Iterativo:** dentro de cada incremento se repiten ciclos de analizar → diseñar → construir → probar → ajustar. Esto es clave para el OCR: la precisión (≥ 95%) no se logra de una sola pasada, sino **midiendo el reconocimiento contra documentos de referencia y ajustando** el preprocesamiento y los parámetros del motor en varias vueltas.

## Por qué este modelo y no otro (justificación)

| Modelo | ¿Encaja con TextExtract? |
|---|---|
| **Cascada** | No. Supone requisitos y solución estables de entrada. En OCR la precisión depende de experimentar y ajustar; una sola pasada secuencial no permite afinar el reconocimiento. |
| **Iterativo e incremental** | **Sí.** Permite afinar la precisión por iteraciones (medir–ajustar) y entregar módulos usables de forma progresiva, reduciendo el riesgo de llegar al final sin cumplir el 95%. |
| **Paralelo puro** | No como eje. Aunque algunas tareas ocurren en paralelo, el valor se construye por incrementos dependientes (no se puede corregir texto —MOD-04— antes de reconocerlo —MOD-03—). |

**Riesgo que mitiga:** el mayor riesgo del proyecto (RSG-01: la precisión cae por debajo del 95% con documentos de mala calidad) se controla mejor iterando: se mide la precisión temprano y seguido, y se ajusta antes de avanzar.

## Relación y orden de los procesos

El orden general de los procesos del ciclo de vida, y cómo se repiten por incremento:

```mermaid
flowchart LR
  A[Requisitos] --> B[Diseno]
  B --> C[Construccion del incremento]
  C --> D[Pruebas y medicion de calidad]
  D --> E{Cumple objetivos del incremento?}
  E -- No --> B
  E -- Si --> F[Incremento entregable]
  F --> G{Quedan incrementos?}
  G -- Si --> A
  G -- No --> H[Integracion y despliegue final]
```

Lectura del diagrama:
- Cada incremento pasa por requisitos → diseño → construcción → pruebas.
- Si las pruebas (por ejemplo, la precisión medida) no cumplen, se vuelve a diseño/construcción (la **iteración**).
- Cuando cumple, ese incremento se entrega y se empieza el siguiente (lo **incremental**).
- Al terminar todos los incrementos, se hace la integración y el despliegue final.

> Como el modelo tiene un **flujo único** con retornos (iteraciones), en el Paso 3 se usa el workflow de GitHub Actions `mapa-procesos-flujo-unico.yml` (no el de procesos en paralelo).
