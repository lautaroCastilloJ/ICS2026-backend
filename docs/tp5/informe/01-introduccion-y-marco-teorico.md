# Informe Técnico Integrador de Métricas y Mejora Continua

**Universidad Tecnológica Nacional · Facultad Regional Tucumán**
**Ingeniería y Calidad del Software 2026 · Curso 4K3 · Trabajo Práctico N° 5**

| Integrante | Legajo |
|---|---|
| Lautaro Castillo (Product Owner) | _____ |
| Luisina Svaldi | _____ |
| Juan Martín Molina Navarro | _____ |
| Mateo Eduardo Arnedo | _____ |

**Fecha:** __/12/2026
**Repositorio:** [lautaroCastilloJ/ICS2026-backend](https://github.com/lautaroCastilloJ/ICS2026-backend)

> **Pendiente (Juan):** completar legajos y fecha de entrega. Los legajos del nombre del tablero son 53813, 50527, 52640 y 53873; falta asignar cada uno a su integrante.

---

## 1. Introducción y objetivo

Durante los Sprints 1 a 3 el equipo construyó la API de un e-commerce en .NET 8, la contenerizó y la despliega en Azure mediante un pipeline de GitHub Actions (TP3), al que se le agregó una suite de pruebas automatizadas que funciona como Quality Gate antes de cada despliegue (TP4). Hasta este punto sabíamos que el sistema **funcionaba**, pero no podíamos responder con datos **qué tan bien** estaba construido, **qué tan predecible** era nuestro proceso ni **qué tan rápido y seguro** entregábamos.

El objetivo de este trabajo es establecer un programa formal de medición sobre tres ejes:

| Eje | Qué se mide | Fuente | Documento de soporte |
|---|---|---|---|
| 1. Producto | Complejidad, deuda técnica, duplicación y cobertura del código | SonarCloud, Roslyn/Roslynator y Coverlet | `TP5-02-metricas-producto.md` |
| 2. Proceso | Velocidad, Lead Time y tiempo en las columnas de calidad | Historial del tablero de Trello (Sprints 1 a 3) | `TP5-03-metricas-proceso.md` |
| 3. Entrega | Métricas DORA: Deployment Frequency, Change Lead Time y MTTR | Historial de ejecuciones de GitHub Actions | `TP5-04-metricas-dora.md` |

Las métricas no se recolectan de forma aislada: se justifican con el paradigma **GQM** (sección 4), se contrastan contra umbrales (sección 5), se relacionan entre sí (sección 6) y alimentan un **plan de mejora bajo el ciclo PDCA** sobre los tres componentes con peor desempeño (sección 7).

## 2. Marco teórico

### 2.1 Para qué se mide

Según Sommerville y el SWEBOK v3, la medición en ingeniería de software persigue dos objetivos:

- **Métricas de control:** se asocian al proceso (esfuerzo, tiempo de ciclo, defectos) y permiten detectar desvíos respecto del plan. En este trabajo, las métricas de Trello y las DORA son métricas de control.
- **Métricas de predicción:** miden atributos internos del producto (tamaño, complejidad, duplicación) para inferir atributos de calidad externos. Las métricas de SonarCloud son métricas de predicción.

### 2.2 Atributos internos y calidad externa

Los atributos externos que nos interesan (mantenibilidad, testeabilidad, analizabilidad) **no se pueden medir directamente**. Se miden atributos internos, como la complejidad ciclomática o la duplicación, bajo la hipótesis de que valores desfavorables en ellos degradan la calidad externa. Por eso los resultados de este informe se leen como **indicios**, no como pruebas: un archivo complejo no es necesariamente defectuoso, pero tiene más probabilidad de serlo y cuesta más modificarlo.

### 2.3 Medidas directas y derivadas

| Tipo | Definición | Ejemplos en este informe |
|---|---|---|
| Directa | No depende de otras medidas | SP completados, cantidad de despliegues, líneas duplicadas, condiciones cubiertas |
| Derivada | Combina dos o más medidas | Velocidad media y su coeficiente de variación, Lead Time medio, cobertura compuesta, Deployment Frequency, ratio T_calidad / Cycle Time |

### 2.4 El paradigma GQM

Formulado por Basili y Rombach, GQM establece que **ninguna métrica se recolecta sin un propósito explícito**. Primero se define una **Meta** (Goal) con su propósito, objeto, punto de vista y contexto; luego las **Preguntas** (Questions) que permiten evaluar si la meta se cumple; y recién después las **Métricas** (Metrics) que responden cada pregunta, con un umbral objetivo. Esa es la estructura de las matrices de la sección 4.

### 2.5 Mejora continua: el ciclo PDCA

El diagnóstico no termina en la medición. Para cada componente con peor desempeño se aplica el ciclo de Deming:

- **Plan:** meta medible y tarea estimada en el backlog.
- **Do:** refactorización en una rama, sin cambiar el comportamiento observable.
- **Check:** nueva medición con las mismas métricas y comparación antes/después.
- **Act:** estandarizar lo que funcionó (Quality Gate, Definition of Done).
