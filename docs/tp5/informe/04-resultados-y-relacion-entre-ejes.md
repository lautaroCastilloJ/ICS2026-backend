## 5. Resultados por eje

Cada métrica se compara contra el umbral definido en las matrices GQM (sección 4). Los valores de producto corresponden al análisis de SonarCloud del 11/12/2026 (commit `d760a22`); los de proceso, a los Sprints 1 a 3; los de entrega, al historial de GitHub Actions hasta el 10/12/2026 23:59 UTC.

### 5.1 Eje 1 · Producto (Matriz 1)

| Pregunta | Métrica | Valor | Umbral | ¿Cumple? |
|---|---|---|---|---|
| Q1 | Métodos con complejidad ciclomática > 10 | 4: `OrderService.GetPagedAsync` (28), `ProductService.GetPagedAsync` (17), `OrderService.CreateOrderAsync` (12), `Order.ChangeStatus` (11) | 0 métodos con CC > 10 | **No** |
| Q1 | Métodos con complejidad cognitiva > 15 | 0 (sin issues de la regla S3776) | 0 métodos con cognitiva > 15 | **Sí** |
| Q1 | Ciclomática / cognitiva por archivo (top 5, referencia) | `ProductService` 52/49, `OrderService` 55/41, `Order` 55/14, `Product` 51/14, `UserService` 25/18 | — | — |
| Q2 | Cobertura compuesta de los servicios críticos | `ProductService` 53,5 %, `OrderService` 39,8 % | ≥ 70 % | **No** |
| Q2 | Cobertura de condiciones del proyecto | 38,6 % (167 de 433) | ≥ 70 % | **No** |
| Q2 | Cobertura compuesta / de líneas del proyecto (referencia) | 55,8 % / 59,3 % | — | — |
| Q3 | Densidad de duplicación | 2,7 % | ≤ 5 % | **Sí**, con salvedad¹ |
| Q3 | Technical Debt Ratio (SQALE) | 0,0 %, rating A | ≤ 5 % | **Sí**, con salvedad² |
| Q3 | Issues Blocker | 1 (S6781, JWT) | 0 | **No** (probable falso positivo, TD-18) |

¹ La duplicación cumple en el promedio, pero está **concentrada al 100 % en tres archivos** del módulo Productos: los dos validadores (77,2 % y 76,0 %) y `ProductService` (15,3 %).

² El 0,0 % no significa "sin deuda". Los 245 code smells provienen de Roslyn y Roslynator, que SonarCloud importa como *issues externos* **sin costo de remediación**, así que el modelo SQALE los suma como 0 minutos. El rating A sobreestima la mantenibilidad. Como indicador de deuda real usamos la cantidad de code smells por regla: las más frecuentes son RCS1194 (43), CA1707 (31), CA1304 (28), CA1848 (28) y CA1311 (27).

**Respuesta a la meta 1:** el código **se lee bien** (ningún método supera la cognitiva de 15), pero **es difícil de probar y está poco probado**: hay 4 métodos con demasiados caminos y menos de 4 de cada 10 condiciones tienen una prueba que las ejercite. La deuda está subestimada por el modelo SQALE.

### 5.2 Eje 2 · Proceso (Matriz 2, Q1 y Q2)

| Pregunta | Métrica | Valor | Umbral | ¿Cumple? |
|---|---|---|---|---|
| Q1 | Velocidad media | 18,7 SP por sprint (16, 21, 19) | — | — |
| Q1 | Coeficiente de variación de la velocidad | 13,5 % | < 15 % | **Sí** |
| Q1 | Ratio de cumplimiento | 94,4 % agregado (51 de 54 SP); Sprint 1: 78,6 %; Sprints 2 y 3: 100 % | ≥ 90 % | **Sí** (el Sprint 1 no) |
| Q2 | Lead Time del tablero, mediana / media | 5,39 / 6,07 días | ≤ 5 días | **No** (por poco) |
| Q2 | Lead Time del Sprint 3, mediana | 2,54 días | ≤ 5 días | **Sí** |
| Q2 | Ratio T_calidad / Cycle Time | 37,2 % agregado; Sprint 3: 95,3 %; 9 de 12 tarjetas > 40 % | ≤ 40 % | **Parcial** |
| Q2 | Eficiencia de flujo (Σ Cycle Time / Σ Lead Time, referencia) | 7,5 % | — | — |

**Respuesta a la meta 2 (proceso):** la velocidad es **estable y predecible**, y el equipo cumple lo que compromete desde el Sprint 2. El problema no es la capacidad sino **el flujo**: las tarjetas pasan la mayor parte de su vida esperando en el Backlog, y en el Sprint 3 el tiempo de calidad dominó el ciclo.

### 5.3 Eje 3 · Entrega (Matriz 2, Q3)

Valores de la tabla DORA del documento `TP5-04-metricas-dora.md`, verificados de forma independiente contra la API de GitHub Actions durante el QA de la tarjeta TP5-04.

| Métrica DORA | Valor | Umbral | ¿Cumple? | Categoría DORA |
|---|---|---|---|---|
| Deployment Frequency | 1,40 despliegues por semana (9 en 6,41 semanas) | ≥ 1 por semana | **Sí** | High |
| Change Lead Time (mediana) | 2,97 h (promedio 12,11 h) | < 1 día | **Sí** | High (cercano a Elite) |
| Time to Restore Service (MTTR) | No aplica: 0 incidentes en `development`/`main` (ilustrativo con la demo del TP4: 0,58 h) | < 1 día | Sin incidentes para medir | No aplica |
| Change Failure Rate | 0 % (0 de 9) | ≤ 15 % | **Sí** | Elite (referencia) |

La muestra es chica (20 ejecuciones, 9 despliegues en unas 6 semanas) y está concentrada en las fechas de entrega de cada TP; las categorías son indicativas.

**Respuesta a la meta 2 (entrega):** una vez que alguien empieza a trabajar en un cambio, el pipeline lo lleva a Azure **rápido y sin fallas**. Pero 0 fallas con 38,6 % de condiciones cubiertas obliga a preguntarse cuánto detecta realmente el Quality Gate (6.1).

### 5.4 Tablero resumen

| Eje | Métricas que cumplen | Métricas que no cumplen o cumplen en parte |
|---|---|---|
| Producto | Cognitiva por método, duplicación global, Debt Ratio (con salvedad) | CC por método, cobertura de servicios críticos, cobertura de condiciones, Blocker |
| Proceso | Variabilidad de la velocidad, cumplimiento | Lead Time del tablero, ratio de calidad (parcial) |
| Entrega | Deployment Frequency, Change Lead Time, Change Failure Rate | MTTR sin datos para evaluar |

## 6. Relación entre ejes

Las métricas no se explican solas: varias se explican entre sí. Estas son las relaciones que encontramos, cada una con los datos que la sostienen.

### 6.1 Pipeline siempre verde + cobertura de condiciones baja = Quality Gate con poca capacidad de detección

- **Entrega:** 0 fallas en `development` en todo el período, Change Failure Rate 0 % y MTTR "no aplica".
- **Producto:** 266 de 433 condiciones (61,4 %) no las ejecuta ninguna prueba; en `OrderService`, el servicio que maneja pedidos y stock, la cobertura de condiciones es 29,7 %.
- **Lectura:** el pipeline no falla porque **solo puede fallar donde hay pruebas**. La única falla del período (la demo del TP4) se detectó porque existía una prueba específica del descuento de stock. Un MTTR perfecto con esta cobertura no demuestra robustez: demuestra que el Quality Gate ve una parte del código. Por eso el plan PDCA (sección 7) pone la cobertura de condiciones ≥ 70 % como meta de los dos servicios críticos.

### 6.2 Complejidad de los servicios críticos ↔ tiempo en las columnas de calidad

- **Producto:** `ProductService` y `OrderService` son los dos archivos con complejidad ciclomática y cognitiva altas a la vez (cociente 0,94 y 0,75).
- **Proceso:** el Sprint 3, el de las tarjetas TP4 que probaron justamente esos dos servicios, tuvo un ratio T_calidad / Cycle Time del **95,3 %**. La TP4-02 (pruebas de esos servicios) tuvo 2 retrocesos de Code Review a In Progress, y las pruebas de la TP4-02 y la TP4-03 obligaron a 4 correcciones de código de producción.
- **Lectura:** la mayor parte del 95,3 % se explica por un desvío de proceso, la [TP4-01] mergeada antes del QA (38,5 h en columnas de calidad). Pero las tarjetas que tocaron los servicios complejos sumaron retrabajo de revisión. La relación es **consistente con la teoría** (más caminos, más que verificar), aunque con 4 tarjetas no alcanza para afirmar una causa.

### 6.3 El cuello de botella está antes del código, no en el pipeline

- **Proceso:** Lead Time del tablero, mediana **5,39 días (≈ 129 h)**; Cycle Time, mediana **2,02 h**; eficiencia de flujo **7,5 %**.
- **Entrega:** Change Lead Time, mediana **2,97 h**.
- **Lectura:** desde el primer commit, un cambio llega a Azure en unas 3 horas; pero la tarjeta que lo origina tardó unas **44 veces más** en recorrer el tablero. Casi todo ese tiempo es **espera en el Backlog**, antes de que nadie empiece. Las dos métricas no se contradicen (miden cosas distintas, ver 3.3): juntas muestran que mejorar el pipeline no acortaría el Lead Time del tablero, y que la mejora está en la planificación. El Sprint 3 lo confirma: al crear las tarjetas justo antes del sprint, el Lead Time bajó a 2,54 días.

### 6.4 El pipeline que entrega rápido es también la principal fuente de issues de seguridad

- **Entrega:** Deployment Frequency High y Change Lead Time High con el workflow `deploy.yml`.
- **Producto:** 6 de los 8 issues de seguridad del proyecto (rating E) están en **ese mismo archivo**: acciones de terceros sin fijar a un SHA (S7637, líneas 94 y 107) y secretos expandidos en bloques `run` (S7636, líneas 88, 89, 102 y 103).
- **Lectura:** la velocidad de entrega se logró sin endurecer la cadena de suministro del pipeline. Fijar las acciones por SHA y pasar los secretos por variables de entorno no cambia ninguna métrica DORA y lleva el rating de seguridad de E a un valor mucho mejor. Proponemos sumarlo al backlog como deuda técnica de CI.

### 6.5 Corregir un defecto funcional agregó deuda estática que nadie vio

- **Proceso:** la TP4-02 corrigió la búsqueda de productos para que no distinguiera mayúsculas, un defecto que **solo apareció gracias a las pruebas** (en SQL Server la collation lo ocultaba).
- **Producto:** esa misma corrección, hecha con `ToLower()`, agregó **22** de los 36 code smells de `ProductService` (reglas CA1304, CA1311 y CA1862, líneas 96–101 y 264–269).
- **Entrega:** el Quality Gate quedó en verde, porque esas reglas son externas, suman 0 minutos de deuda y no forman parte de las condiciones del Quality Gate de SonarCloud.
- **Lectura:** el Quality Gate actual controla pruebas y build, pero **no impide que crezca la deuda estática**. El plan propone agregar condiciones sobre código nuevo (sección 7) para que el análisis de producto también participe del gate de entrega.

### 6.6 Duplicación de validadores ↔ riesgo de inconsistencia no detectado

- **Producto:** 6 de 7 reglas copiadas entre los validadores de alta y modificación, y `ProductUpdateRequestValidator` con **0 % de cobertura**.
- **Proceso:** cada cambio de regla de negocio sobre productos hay que implementarlo y revisarlo dos veces.
- **Lectura:** es el caso típico donde la duplicación y la falta de pruebas se potencian: si las dos copias divergen, ni la revisión (que tiene que mirar dos archivos) ni el Quality Gate (que no ejecuta el validador de modificación) lo detectan.
