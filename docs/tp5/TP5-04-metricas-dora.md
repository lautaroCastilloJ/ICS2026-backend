# TP5-04 – Métricas DORA del pipeline

**Fuente de datos:** GitHub Actions, workflow `CI/CD - Test, Build and Deploy to Azure App Service` (`.github/workflows/deploy.yml`).  
**Fecha de corte:** 10/12/2026 23:59 UTC (se excluyen ejecuciones posteriores para mantener los valores reproducibles).

---

## 1. Fuente y definición de despliegue (CA5)

Al analizar `.github/workflows/deploy.yml`, el workflow se dispara ante `push`, `pull_request` hacia `development`/`main` y de forma manual (`workflow_dispatch`). Sin embargo, los pasos que construyen la imagen y despliegan en Azure tienen la condición `if: github.event_name != 'pull_request'`.

Por lo tanto, se adopta la siguiente regla para determinar qué ejecuciones cuentan como despliegue:

| Tipo de ejecución | ¿Cuenta como despliegue? | Motivo |
| :--- | :---: | :--- |
| `push` a `development` (merge de PR) en verde | **Sí** | Es el único caso en el que se ejecuta efectivamente el deploy a Azure. |
| `pull_request` (verde o rojo) | **No** | Solo valida tests y build; los pasos de deploy se saltean. |
| `workflow_dispatch` (run #11, rama demo) | **No** | Corrida manual sobre una rama de prueba; además falló en tests. |
| PR demo #11 `"[DEMO - NO MERGEAR]"` (run #10) | **No** | Falla intencional del TP4 para demostrar el Quality Gate; nunca se mergeó. |

Aplicando esta regla hasta la fecha de corte (`10/12/2026 23:59 UTC`), de las **20 ejecuciones** registradas en el período, **9 corresponden a despliegues efectivos**.

---

## 2. Deployment Frequency (CA1)

**Fórmula:** `DF = Cantidad de despliegues / Período en semanas`

| Run # | Fecha (UTC) | Rama | PR mergeado |
| :---: | :---: | :--- | :--- |
| #2 | 2026-10-27 | `development` | PR #6 |
| #4 | 2026-11-21 | `development` | PR #7 |
| #6 | 2026-11-21 | `development` | PR #8 |
| #8 | 2026-11-22 | `development` | PR #9 |
| #12 | 2026-11-22 | `development` | PR #10 |
| #14 | 2026-11-22 | `development` | PR #12 |
| #16 | 2026-12-07 | `development` | PR #13 |
| #18 | 2026-12-10 | `development` | PR #14 |
| #20 | 2026-12-10 | `development` | PR #15 |

* **Período analizado:** desde el primer despliegue (`27/10/2026 03:13 UTC`) hasta la fecha de corte (`10/12/2026 23:59 UTC`) = **44,87 días** (**6,41 semanas**).
* **Cálculo:** `9 / 6,41 = 1,40 despliegues/semana`.
* **Observación:** los despliegues no son uniformes, sino que se concentran en ráfagas cercanas a las fechas de entrega de cada TP (3 semanas con actividad efectiva: 1 despliegue en la semana del 27/10, 5 en la semana del 21–22/11 y 3 en la semana del 07–10/12; tomando solo las semanas con actividad, el promedio sería de 3,00 despliegues/semana).

---

## 3. Change Lead Time (CA2)

**Fórmula:** `CLT = Fin del job build-and-deploy (UTC) − Primer commit del PR (UTC)`

Se informa la **mediana** como métrica principal ya que un PR abierto durante varios días distorsiona el promedio.

| PR | Run # | Primer commit (UTC) | Fin del deploy (UTC) | CLT (horas) |
| :---: | :---: | :---: | :---: | :---: |
| #6 | #2 | 2026-10-26 04:41:03 | 2026-10-27 03:15:17 | 22,57 |
| #7 | #4 | 2026-11-21 07:21:15 | 2026-11-21 13:16:05 | 5,91 |
| #8 | #6 | 2026-11-21 17:08:46 | 2026-11-21 22:17:54 | 5,15 |
| #9 | #8 | 2026-11-21 22:59:22 | 2026-11-22 00:21:22 | 1,37 |
| #10 | #12 | 2026-11-22 20:28:36 | 2026-11-22 21:40:15 | 1,19 |
| #12 | #14 | 2026-11-22 22:13:26 | 2026-11-22 22:54:20 | 0,68 |
| #13 | #16 | 2026-12-05 00:02:47 | 2026-12-07 20:58:56 | 68,94 |
| #14 | #18 | 2026-12-10 13:57:31 | 2026-12-10 16:55:54 | 2,97 |
| #15 | #20 | 2026-12-10 18:56:07 | 2026-12-10 19:06:53 | 0,18 |
| **Mediana** | — | — | — | **2,97** |
| *Promedio (ref.)* | — | — | — | *12,11* |

* **Interpretación:** La mitad de los cambios llegaron a Azure en menos de **3 horas** desde su primer commit. El promedio (`12,11 h`) resulta mucho mayor debido a valores atípicos como el PR #13 (`68,94 h`) y el PR #6 (`22,57 h`), que permanecieron abiertos varios días antes de integrarse.

---

## 4. MTTR – Mean Time to Recovery (CA3)

**Fórmula:** `MTTR = Primer run en verde posterior − Falla`

Al revisar el historial completo de `deploy.yml` hasta la fecha de corte, las únicas ejecuciones con resultado `failure` son:

| Run # | Evento | Rama | Inicio (UTC) | Motivo |
| :---: | :--- | :--- | :---: | :--- |
| #10 | `pull_request` | `test/demo-quality-gate-bloqueado` | 2026-11-22 21:05:29 | Falla provocada intencionalmente en el TP4 (PR demo #11). |
| #11 | `workflow_dispatch` | `test/demo-quality-gate-bloqueado` | 2026-11-22 21:14:56 | Corrida manual sobre la misma rama de demostración. |

* **MTTR real:** **No aplica** (0 incidentes en `development`/`main` dentro del período analizado).
* **Cálculo ilustrativo (con la demo del TP4):** tomando como referencia la falla del run #10 (`2026-11-22 21:05:29 UTC`) hasta la finalización del primer run en verde posterior del pipeline, run #12 (`2026-11-22 21:40:15 UTC`), el tiempo transcurrido es de **34 min 46 seg (`0,58 horas`)**. Se aclara que **no representa una recuperación real**, ya que la rama de demo nunca fue corregida ni mergeada.
* **Change Failure Rate (métrica DORA complementaria):** `0 despliegues fallidos / 9 despliegues totales = 0%`.
* **Análisis:** Un MTTR sin incidentes (y un CFR del 0%) no garantiza necesariamente que el sistema sea robusto; también puede indicar que el Quality Gate actual detecta pocos defectos. La cobertura de condiciones registrada en SonarCloud es del **38,6%**, por lo que existen ramas del código que ningún test ejercita (esta relación entre ejes se retoma en el informe integrador TP5-05).

---

## 5. Tabla resumen DORA (CA4)

Clasificación según los umbrales de la guía de la cátedra (sección 4):

| Métrica | Valor obtenido | Categoría DORA | Justificación |
| :--- | :--- | :---: | :--- |
| **Deployment Frequency** | 1,40 despliegues/semana | **High** | Se ubica dentro del rango *High* (entre 1 por semana y 1 por mes). |
| **Change Lead Time (mediana)** | 2,97 horas | **High** | Cae en el hueco entre *Elite* (< 1 h) y *High* (1 día a 1 semana); se asigna *High* por superar el umbral de 1 hora, aunque con tendencia cercana a *Elite*. |
| **MTTR** | No aplica (0 incidentes) | **No aplica** | No hubo fallas en `development`/`main`. *(Solo como referencia ilustrativa, la demo arrojó 0,58 h, equivalente a Elite, pero no es una recuperación real).* |
| *Change Failure Rate (opc.)* | *0% (0/9)* | *Elite (ref.)* | *Ningún despliegue a Azure falló durante el período.* |

> **Advertencia sobre la muestra:** La muestra es chica (20 ejecuciones, 9 despliegues en unas 6 semanas) y está concentrada en las fechas de entrega de cada TP; las categorías son indicativas, no estadísticamente representativas.

---

## 6. Evidencia

* **Historial de ejecuciones del workflow `deploy.yml` (pestaña Actions):**

![Ejecuciones de deploy.yml](img/11-actions-deploy.png)

* **Ejemplo de cálculo de Change Lead Time (pestaña Commits del PR y job `build-and-deploy`):**

![Ejemplo de cálculo de CLT](img/12-clt-ejemplo.png)