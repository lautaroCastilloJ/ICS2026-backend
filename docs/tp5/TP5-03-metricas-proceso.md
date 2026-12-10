# TP5-03 · Métricas de proceso del tablero de Trello (Sprints 1 a 3)

> **Fuente:** historial de actividad del tablero [UTN-ICS2026-4K3](https://trello.com/b/9MJlqhcF), que incluye la creación y los movimientos entre columnas de las tarjetas archivadas. Extraído el 10/12/2026. Horas en hora de Argentina (UTC−3).
> **Alcance:** las 12 tarjetas que llegaron a Done en los Sprints 1 a 3. [SEC-07] no se terminó (volvió al Backlog) y queda fuera de los tiempos.
> **Planilla por tarjeta (CA4):** [`TP5-03-planilla-tarjetas.csv`](TP5-03-planilla-tarjetas.csv).

## Definiciones

| Métrica | Fórmula | Unidad |
|---|---|---|
| Velocidad | SP de las tarjetas que llegaron a Done cumpliendo la DoD | SP / Sprint |
| Ratio de cumplimiento | SP comprometidos completados / SP comprometidos | % |
| Variabilidad | Coeficiente de variación de la velocidad (desvío estándar muestral / media) | % |
| Lead Time | Última llegada a Done − creación de la tarjeta en Backlog | días |
| Cycle Time | Última llegada a Done − primera entrada a In Progress | horas |
| T_calidad | Última salida de In QA − primera entrada a In Code Review | horas |
| Ratio de calidad | T_calidad / Cycle Time (alerta si supera el 40 %) | % |

**Casos borde:**
- Si una tarjeta volvió de Done a To Do, se toma su **último ciclo**. Es el caso de [SEC-01], que se movió a Done por error y se reabrió.
- Si volvió de Done a In QA, se mantiene el ciclo original y se toma la **última** salida de In QA. Es el caso de [TP4-01], al que se le agregó evidencia después del merge.
- Los retrocesos (In Code Review → In Progress, In QA → In Code Review, etc.) se cuentan en la planilla como indicador de retrabajo.

## 1. Velocidad y cumplimiento (CA1)

![Velocidad por Sprint](img/09-velocidad.png)

| Sprint | SP comprometidos | SP comprometidos completados | Cumplimiento | Velocidad (SP en Done) |
|---|---|---|---|---|
| Sprint 1 | 14 | 11 | 78,6 % | 16 (incluye [TD-04], 5 SP, incorporada durante el Sprint) |
| Sprint 2 | 21 | 21 | 100 % | 21 |
| Sprint 3 | 19 | 19 | 100 % | 19 |
| **Media** | | | | **18,7** |

**Variabilidad:** desvío estándar muestral = 2,52 SP, así que el **coeficiente de variación es 13,5 %**, por debajo del umbral de Kniberg (15 %). La mayor desviación es la del Sprint 1, un 14,3 % por debajo de la media.

**Interpretación:**
- La velocidad es **estable** y predecible, y justifica el compromiso de 19 SP del Sprint 4.
- El Sprint 1 fue el único sin cumplimiento total: [SEC-07] volvió al Backlog y entró trabajo no planificado ([TD-04]). Es el patrón típico de un primer Sprint sin velocidad histórica.
- Los Sprints 2 y 3 cumplieron el 100 %. En el Sprint 2 hizo falta extender la duración (se comprometió por encima de la velocidad observada).

## 2. Lead Time (CA2)

| Alcance | Media (días) | Mediana (días) |
|---|---|---|
| Sprint 1 | 7,14 | 7,18 |
| Sprint 2 | 8,54 | 9,48 |
| Sprint 3 | 2,52 | 2,54 |
| **Total (12 tarjetas)** | **6,07** | **5,39** |

**Interpretación:**
- La media supera a la mediana: hay un sesgo a la derecha, causado por [DOC-01] y [CI-01] (15 días cada una). Se crearon el 08/10, pero la planificación del Sprint 2 se completó recién el 23/10, así que esperaron 15 días en el Backlog.
- El Sprint 3 bajó el Lead Time a 2,5 días porque las tarjetas se crearon justo antes de empezar el Sprint.
- **Eficiencia de flujo:** la suma de los Cycle Time (131,9 h) es apenas el **7,5 %** de la suma de los Lead Time (1.747 h). Casi todo el Lead Time es **espera antes de empezar** (Backlog y To Do), no trabajo.

## 3. T_calidad sobre Cycle Time (CA3)

![Cycle Time por tarjeta](img/10-cycle-time.png)

| Tarjeta | Sprint | SP | Cycle Time (h) | T_calidad (h) | Ratio | > 40 % | Retrocesos |
|---|---|---|---|---|---|---|---|
| SEC-01 | 1 | 3 | 0,02 | 0,01 | 53,4 % | Sí | 2 |
| SEC-02 | 1 | 3 | 1,21 | 1,14 | 94,7 % | Sí | 0 |
| SEC-03 | 1 | 5 | 2,86 | 0,00 | 0,2 % | No | 1 |
| TD-04 | 1 | 5 | 0,03 | 0,02 | 59,6 % | Sí | 0 |
| CFG-01 | 2 | 3 | 0,34 | 0,28 | 82,3 % | Sí | 0 |
| DOC-01 | 2 | 5 | 3,63 | 0,37 | 10,3 % | No | 1 |
| CI-01 | 2 | 5 | 0,77 | 0,72 | 93,3 % | Sí | 1 |
| CD-01 | 2 | 8 | 74,58 | 0,34 | 0,5 % | No | 0 |
| TP4-01 | 3 | 3 | 38,89 | 38,55 | 99,1 % | Sí | 1 |
| TP4-02 | 3 | 5 | 5,46 | 5,13 | 94,0 % | Sí | 2 |
| TP4-03 | 3 | 8 | 2,04 | 1,36 | 66,6 % | Sí | 0 |
| TP4-04 | 3 | 3 | 2,01 | 1,09 | 54,2 % | Sí | 0 |

| Alcance | Cycle Time medio / mediano (h) | T_calidad medio / mediano (h) | Ratio agregado (ΣT_calidad / ΣCycle Time) | Tarjetas > 40 % |
|---|---|---|---|---|
| Sprint 1 | 1,03 / 0,62 | 0,29 / 0,01 | 28,6 % | 3 de 4 |
| Sprint 2 | 19,83 / 2,20 | 0,43 / 0,36 | 2,2 % | 2 de 4 |
| Sprint 3 | 12,10 / 3,75 | 11,53 / 3,24 | **95,3 %** ⚠️ | 4 de 4 |
| **Total** | **10,99 / 2,02** | **4,09 / 0,55** | **37,2 %** | **9 de 12** ⚠️ |

**Interpretación:**
- **El Sprint 3 supera claramente el umbral del 40 %:** el 95 % del tiempo de ciclo transcurrió en revisión y QA. La causa principal es [TP4-01]: 38,5 h en las columnas de calidad, porque se mergeó antes del QA y la evidencia se cargó al día siguiente (desvío ya detectado en la retrospectiva del Sprint 3). [TP4-02] suma 2 retrocesos de In Code Review a In Progress, o sea retrabajo por revisión.
- **El Sprint 2 está por debajo** (2,2 %) porque [CD-01] concentró 74,6 h de implementación (configuración de Azure) y la revisión fue corta.
- **Limitación de los datos (Sprint 1 y CFG-01):** hay Cycle Times de minutos (SEC-01: 1 minuto, TD-04: 2 minutos). El trabajo se hizo fuera del tablero y las tarjetas se movieron "en lote" después. En esas tarjetas el Cycle Time mide cuándo se **registró** el avance, no cuánto se **trabajó**. Es un hallazgo de proceso en sí mismo: el tablero solo produce métricas confiables si se mueve en el momento en que cambia el estado real.
- **Retrabajo:** 8 retrocesos en 12 tarjetas (0,67 por tarjeta), concentrados en tarjetas con revisión cruzada.

## 4. Trazabilidad (CA4)

Cada valor de las secciones 2 y 3 sale de la planilla [`TP5-03-planilla-tarjetas.csv`](TP5-03-planilla-tarjetas.csv). La planilla tiene, por tarjeta, las cinco fechas usadas (creación, entrada a In Progress, entrada a In Code Review, salida de In QA y llegada a Done). Cada fecha se puede verificar en el menú **Actividad** de la tarjeta en Trello, incluidas las archivadas (Menú del tablero → Elementos archivados).

## 5. Gráficos (CA5)

- `img/09-velocidad.png`: SP comprometidos y completados por Sprint.
- `img/10-cycle-time.png`: Cycle Time por tarjeta, con la porción de T_calidad.

## Conclusiones para el informe integrador (TP5-05)

1. **Velocidad estable** (CV 13,5 % < 15 %): el equipo planifica bien la capacidad.
2. **Cuello de botella en calidad en el Sprint 3** (95 % del Cycle Time en revisión y QA), asociado a merges antes del QA y a retrabajo en la revisión.
3. **Eficiencia de flujo del 7,5 %:** la mayor parte del Lead Time es espera en el Backlog.
4. **Calidad del dato:** el tablero se actualiza por lotes, así que en el Sprint 1 el Cycle Time no es confiable. Acción propuesta: mover la tarjeta en el momento del cambio de estado real.
