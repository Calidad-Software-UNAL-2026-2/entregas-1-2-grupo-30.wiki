# Paso 1 — Extensión del Modelo Verbal

> Recuerda: mínimo 1 funcionalidad adicional + 1 requisito de calidad
> asociado, señalados explícitamente como decisión del equipo (no parte
> del enunciado original).

El modelo verbal del proyecto **TextExtract** describe un OCR que convierte documentos escaneados (JPEG, PNG, PDF) en texto editable, con un editor donde el usuario corrige el resultado antes de guardarlo. El enunciado fija una precisión de reconocimiento de al menos 95%, pero **no dice nada sobre qué hace el usuario con el 5% restante de errores**: hoy tendría que releer el documento completo para encontrarlos. Esa es la brecha que extendemos.

## Funcionalidad adicional propuesta por el equipo

**Revisión asistida por nivel de confianza.**

El motor OCR, además de devolver el texto, entrega un **puntaje de confianza** por cada palabra (qué tan seguro está de haberla leído bien). TextExtract usará ese puntaje para ayudar a corregir:

- En el editor, las palabras cuya confianza esté por debajo de un **umbral configurable** (por defecto 85%) se **resaltan** y se pueden recorrer una por una, de la más dudosa a la menos dudosa.
- Así el usuario corrige primero lo que probablemente está mal, en lugar de releer todo el documento.
- Para documentos con estructura conocida (por ejemplo facturas o formularios), el sistema sugiere el valor más probable de cada campo dudoso.

> **Esta funcionalidad es una decisión del equipo, no parte del enunciado original.** El enunciado solo pide que exista un editor de corrección; nosotros agregamos la lógica que prioriza qué corregir usando la confianza del OCR.

## Requisito de calidad asociado

**Eficiencia del esfuerzo de corrección.**

En un documento de 10 páginas con calidad de escaneo media, la revisión asistida debe permitir que el usuario localice y corrija los errores del OCR en un tiempo **al menos 40% menor** que haciendo la revisión manual completa (releyendo todo). Se mediría en pruebas con usuarios reales, comparando el tiempo de corrección con y sin la ayuda del resaltado por confianza.

> Este requisito es de la característica de calidad **eficiencia / usabilidad** y también es una decisión del equipo.

## Justificación de la decisión

El valor real del producto no es solo "leer" el documento, sino ahorrarle trabajo a quien lo digitaliza. Ningún OCR acierta el 100%: incluso con el 95% exigido, en un documento largo quedan decenas de errores dispersos. Si el usuario tiene que buscarlos a ojo, el beneficio de digitalizar casi desaparece, porque releer es casi tan lento como transcribir. Aprovechar el puntaje de confianza —un dato que el motor OCR ya produce— para dirigir la atención del usuario convierte la precisión del 95% en una ventaja aprovechable, y es especialmente útil en los sectores del enunciado (salud, finanzas, educación), donde un error no detectado en una cifra o un nombre puede tener consecuencias serias.
