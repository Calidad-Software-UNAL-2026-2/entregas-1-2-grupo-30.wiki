# Entrega 2 · Paso 4 — Ciclo de Mejora Continua (PDCA)

Se simula **un (1) ciclo PDCA** (Deming) sobre uno de los procesos críticos del Paso 3. En CMMI corresponde al área de Análisis y Resolución de Causas (CAR).

**Proceso elegido:** Verification ([[E2-03b-KPI-Verification]]). Se elige porque gobierna el riesgo más alto del proyecto (RSG-01, precisión < 95%).

## 1. Disparo

Durante la construcción del núcleo OCR (actividad [ACT-04], semanas 7–13), en el punto de control del hito **H3**, el KPI-V2 (eficacia de detección de defectos de precisión) se mide en **72%**, por debajo de su umbral de alerta (75%). Es decir, casi 3 de cada 10 defectos de precisión se están escapando de la verificación hacia incrementos posteriores.

**Línea base del ciclo:** KPI-V2 = 72%.

**¿Por qué es una desviación real y no variación normal?** Porque cruza el umbral de alerta definido y se repite en dos mediciones seguidas del hito; no es un dato aislado. Además coincide con la aparición de defectos de precisión en documentos que ya se habían dado por verificados.

## 2. Planificar (Plan)

### Diagrama de Ishikawa (causas del escape de defectos)

```mermaid
flowchart LR
  P[KPI-V2 bajo: defectos de precision se escapan] 
  PE[Personas] --> P
  PR[Proceso] --> P
  HE[Herramientas] --> P
  DA[Datos] --> P
  PE -.- PE1[Una sola persona verifica, sin revision cruzada]
  PR -.- PR1[No hay criterio de verificacion por tipo de documento]
  PR -.- PR2[Se verifica solo al final del incremento, no por lote]
  HE -.- HE1[Conjunto de prueba ground truth pequeno y poco variado]
  DA -.- DA1[Faltan documentos de baja calidad en el set de prueba]
```

### 5 porqués (sobre la causa del proceso/datos)

1. ¿Por qué se escapan defectos de precisión? Porque la verificación no los detecta.
2. ¿Por qué no los detecta? Porque el conjunto de prueba (ground truth) no incluye los casos donde el OCR falla.
3. ¿Por qué no los incluye? Porque el set se armó con documentos de buena calidad, no con los difíciles (baja calidad, tablas).
4. ¿Por qué se armó así? Porque no había un criterio que exigiera cubrir cada tipo de documento del dominio.
5. ¿Por qué no había criterio? Porque el procedimiento de verificación no define la composición mínima del conjunto de prueba.

**Hipótesis de causa raíz:** el procedimiento de verificación no exige un conjunto de prueba representativo (que incluya documentos de baja calidad y layouts complejos), así que la verificación "pasa" con casos fáciles y los defectos reales se escapan.

**Plan de acción:**
| Acción | Responsable | Plazo | KPI esperado |
|---|---|---|---|
| Definir la composición mínima del ground truth (incluir ≥ 30% de documentos de baja calidad y con tablas) | jgrajalesa | 1 semana | — |
| Ampliar el conjunto de prueba con esos casos | jgrajalesa | 1 semana | — |
| Re-verificar el incremento con el nuevo set | jgrajalesa | 2 días | KPI-V2 ≥ 90% |

## 3. Hacer (Do)

Se ejecuta a pequeña escala: se amplía el conjunto de prueba con 15 documentos difíciles (baja calidad, facturas con tablas) y se re-verifica el módulo OCR. Desviación observada: el reprocesamiento tomó más tiempo del previsto por tener que etiquetar manualmente el texto correcto de los nuevos documentos.

## 4. Verificar (Check)

Nueva medición simulada del KPI-V2 tras ampliar el set: **91%** (vs. línea base 72%, meta 90%). La hipótesis se confirma: al verificar contra casos representativos, la verificación detecta los defectos que antes se escapaban.

## 5. Actuar (Act)

Como la mejora alcanza la meta, se **estandariza**:
- Se actualiza el **procedimiento de verificación** (proceso del Paso 7, [[07c-Proceso-Verification]]) para exigir que el conjunto de prueba incluya una cuota mínima de documentos de baja calidad y con tablas.
- Se registra el cambio en el **PMP** ([[08a-PMP]], sección 8.2).
- Queda como práctica permanente del equipo (ver [[E2-05a-Practicas-Mejora-Continua]]).
