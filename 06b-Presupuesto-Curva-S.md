# Paso 6 — Presupuesto y Curva S

## Costo base del trabajo (BAC)

A partir del esfuerzo estimado (~970 horas) repartido por perfiles, con tarifas de referencia:

| Perfil | Horas | Tarifa/h (COP) | Costo |
|---|:---:|:---:|:---:|
| Líder de proyecto | 120 | 60.000 | 7.200.000 |
| Desarrollador backend / OCR | 400 | 50.000 | 20.000.000 |
| Desarrollador frontend / editor | 250 | 45.000 | 11.250.000 |
| Analista de calidad / pruebas | 150 | 45.000 | 6.750.000 |
| Diseñador UX | 50 | 45.000 | 2.250.000 |
| **Costo base del trabajo (BAC)** | **970** | | **47.450.000** |

A esto se suma infraestructura (nube, motor OCR, almacenamiento) estimada en **COP 5.000.000** para los 6 meses, dando un **costo directo ≈ COP 52.450.000**.

## Reservas

- **Reserva de contingencia (riesgos conocidos):** porcentaje fijo del costo directo para cubrir los riesgos del registro del Paso 5. Dado el peso del RSG-01 (precisión) y RSG-03 (rendimiento), se fija en **15% del costo directo ≈ COP 7.870.000**. Es una reserva de referencia por porcentaje, no un cálculo de valor monetario esperado (el registro de riesgos del Paso 5 usa una escala cualitativa probabilidad × impacto, no probabilidades ni costos numéricos por riesgo).
- **Línea base de costo = costo directo + contingencia ≈ COP 60.320.000.**
- **Reserva de gestión (riesgos desconocidos):** 8% de la línea base ≈ **COP 4.826.000**.

## Presupuesto total del proyecto

| Concepto | Monto (COP) |
|---|:---:|
| Costo directo (trabajo + infraestructura) | 52.450.000 |
| + Reserva de contingencia (15%) | 7.870.000 |
| = Línea base de costo | 60.320.000 |
| + Reserva de gestión (8%) | 4.826.000 |
| **= Presupuesto total** | **≈ 65.146.000** |

## Curva S (valor planificado acumulado)

Distribución del gasto planificado (PV) a lo largo de los 6 meses (24 semanas), agrupado por hitos. El gasto es bajo al inicio (planeación), sube fuerte en el medio (construcción del motor OCR y módulos) y se aplana al final (pruebas y despliegue): la forma de "S".

| Mes | % acumulado | Costo acumulado (COP, sobre línea base) |
|:---:|:---:|:---:|
| 1 | 10% | 6.032.000 |
| 2 | 25% | 15.080.000 |
| 3 | 45% | 27.144.000 |
| 4 | 70% | 42.224.000 |
| 5 | 90% | 54.288.000 |
| 6 | 100% | 60.320.000 |

```mermaid
xychart-beta
  title "Curva S - Valor planificado acumulado (% )"
  x-axis [Mes1, Mes2, Mes3, Mes4, Mes5, Mes6]
  y-axis "Porcentaje acumulado" 0 --> 100
  line [10, 25, 45, 70, 90, 100]
```

> Las tarifas y montos son estimaciones de referencia para la planeación; la curva S muestra el patrón esperado de ejecución del presupuesto, no un compromiso contractual de cifras exactas.
