# Paso 6 — Estimación de Esfuerzos: Introducción y Tailoring

## Tailoring normativo

### ISO/IEC/IEEE 12207:2017 — Project Planning process (6.3.1)

El cronograma, la estimación y el presupuesto se enmarcan en el proceso **Project Planning (6.3.1)**.

- **Propósito (cita textual, 6.3.1.1):** *"The purpose of the Project Planning process is to produce and coordinate effective and workable plans."*
- **Resultados (cita textual, 6.3.1.2):** *"a) Objectives and plans are defined. b) Roles, responsibilities, accountabilities, and authorities are defined. c) Resources and services necessary to achieve the objectives are formally requested and committed. d) Plans for the execution of the project are activated."*
- **Actividad relevante (cita textual, 6.3.1.3 b):** *"Plan project and technical management"*, cuyas tareas incluyen *"Define and maintain a project schedule based on management and technical objectives and work estimates"* y *"Define the costs and plan a budget"*.

### CMMI — Project Planning (PP)

Complementa la 12207 con prácticas específicas de estimación y cronograma:

- **SG 1 Establish Estimates:**
  - SP 1.1 Estimate the Scope of the Project (a partir del EDT/WBS del Paso 4).
  - SP 1.2 Establish Estimates of Work Product and Task Attributes (FPA y Planning Poker).
  - SP 1.4 Estimate Effort and Cost.
- **SG 2 Develop a Project Plan:**
  - SP 2.1 Establish the Budget and Schedule (PERT/CPM, Gantt, curva S).

## Cómo el equipo aborda la estimación, el cronograma y el presupuesto

1. Se estima el **tamaño funcional** con Análisis de Puntos de Función (FPA) y se contrasta con **Planning Poker** por módulo; ambas técnicas se expresan en horas y deben converger.
2. Del EDT (Paso 4) se derivan las **actividades**, **agrupadas por los tres incrementos** del modelo de ciclo de vida ([[04c-Modelo-Ciclo-Vida]]), cada una con estimación **PERT** (optimista, probable, pesimista).
3. Se calcula la **ruta crítica (CPM)** y se construye el **Gantt** con fechas reales (vista Roadmap del Project).
4. Se define el **presupuesto** con reservas de contingencia y de gestión, y la **curva S**.

---

## Estimación por Puntos de Función (FPA)

Conteo de componentes funcionales de TextExtract (puntos de función no ajustados, UFP):

| Componente | Descripción | Cantidad | Complejidad | PF c/u | Subtotal |
|---|---|:---:|:---:|:---:|:---:|
| ILF | Usuarios | 1 | Baja | 7 | 7 |
| ILF | Documentos | 1 | Alta | 15 | 15 |
| ILF | Texto extraído + metadatos | 1 | Media | 10 | 10 |
| ILF | Configuración del OCR | 1 | Baja | 7 | 7 |
| EIF | Motor OCR externo | 1 | Media | 7 | 7 |
| EIF | Gestor documental externo | 1 | Media | 7 | 7 |
| EI | Subir documento | 1 | Alta | 6 | 6 |
| EI | Configurar OCR | 1 | Media | 4 | 4 |
| EI | Editar/corregir texto | 1 | Alta | 6 | 6 |
| EI | Gestionar usuarios | 1 | Media | 4 | 4 |
| EO | Informe de rendimiento | 1 | Media | 5 | 5 |
| EO | Exportar PDF buscable | 1 | Alta | 7 | 7 |
| EQ | Consultar estado | 1 | Baja | 3 | 3 |
| EQ | Buscar texto | 1 | Media | 4 | 4 |
| **UFP total** | | | | | **92** |

**Factor de ajuste (VAF):** se estiman las 14 características generales del sistema con un total (TDI) estimado de **40** (influencia media-alta en rendimiento, procesamiento complejo del OCR y seguridad).

- VAF = 0.65 + (0.01 × 40) = **1.05**
- **AFP = UFP × VAF = 92 × 1.05 ≈ 97 puntos de función ajustados.**

**Esfuerzo estimado:** con una productividad de ~10 h/PF (franja alta por el preprocesamiento y el ajuste de precisión del OCR):
- Esfuerzo ≈ 97 × 10 = **970 horas-hombre** (≈ 6 meses con un equipo pequeño, coherente con el modelo verbal).

---

## Contraste con Planning Poker (por módulo)

Estimación ágil en puntos de historia (escala Fibonacci) por módulo, para contrastar el FPA:

| Módulo | Puntos de historia |
|---|:---:|
| MOD-00 Transversal | 8 |
| MOD-01 Carga e ingesta | 13 |
| MOD-02 Preprocesamiento | 13 |
| MOD-03 Motor OCR | 21 |
| MOD-04 Editor y corrección | 13 |
| MOD-05 Exportación y almacenamiento | 8 |
| MOD-06 Administración e informes | 8 |
| **Total** | **84** |

**De puntos de historia a horas.** Para contrastar el Planning Poker con el FPA en la misma unidad, se convierten los puntos de historia a horas con un factor de conversión del equipo. Con **~11.5 h por punto** (ritmo propio de un equipo pequeño que incluye análisis, construcción, pruebas y ajuste del incremento):

- Esfuerzo (Planning Poker) ≈ 84 × 11.5 = **966 ≈ 970 horas-hombre.**

**Convergencia de las dos técnicas.** FPA estima ≈ 970 h (97 PF × 10 h/PF) y Planning Poker estima ≈ 970 h (84 pts × 11.5 h/pt). Las dos técnicas, partiendo de bases distintas (tamaño funcional vs. estimación ágil por consenso), **coinciden en ~970 horas**, lo que da confianza a la estimación. Además, ambas señalan el mismo núcleo pesado: MOD-03 (motor OCR) y MOD-02/MOD-01, coherente con que la precisión (≥ 95%) es lo más difícil del proyecto.

> El cronograma (actividades agrupadas por incremento, con PERT y ruta crítica) está en los issues `[ACT-XX]` y en la vista Roadmap. El presupuesto y la curva S están en [[06b-Presupuesto-Curva-S]].
