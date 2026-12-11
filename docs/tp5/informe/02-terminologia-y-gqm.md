## 3. Terminología: cátedra vs. industria

Al cruzar la bibliografía de la cátedra (Sommerville, SWEBOK v3, ISO 9126) con las herramientas que usamos (SonarCloud, DORA/Datadog) aparecen términos que no coinciden. Para cada caso dejamos explícito qué mapeo usamos y por qué.

### 3.1 ISO/IEC 9126 vs. ISO/IEC 25010 (mantenibilidad)

| ISO 9126 (SWEBOK v3, cátedra) | ISO 25010 (SQuaRE, industria) | Métrica que la representa en este informe |
|---|---|---|
| Analizabilidad | Analizabilidad | Complejidad cognitiva |
| Cambiabilidad | Modificabilidad | Duplicación, deuda técnica |
| Estabilidad | Modificabilidad y Modularidad | Cobertura de condiciones (riesgo de efectos colaterales no detectados) |
| Testeabilidad | Testeabilidad | Complejidad ciclomática, cobertura |
| — | Reusabilidad | Duplicación (código copiado en lugar de reutilizado) |

**Mapeo elegido: ISO 25010**, porque es la norma vigente y la que usa SonarCloud para clasificar los issues. La Cambiabilidad y la Estabilidad de la 9126 quedan absorbidas en la Modificabilidad y la Modularidad de la 25010; la tabla anterior permite leer los resultados con cualquiera de las dos normas.

### 3.2 Complejidad ciclomática (McCabe) vs. complejidad cognitiva (SonarSource)

- **Ciclomática:** cuenta los caminos independientes de ejecución (decisiones + 1). Indica cuántos casos de prueba hacen falta como mínimo para cubrir todas las ramas, así que la usamos para la **testeabilidad**.
- **Cognitiva:** penaliza el anidamiento y los saltos de flujo, no la cantidad de casos. Un `switch` de 10 casos tiene ciclomática 10 pero se lee fácil; tres `if` anidados tienen ciclomática 4 y cognitiva 6 o más. La usamos para la **analizabilidad**.

**Mapeo elegido: reportamos las dos.** Su cociente resultó útil para priorizar: las entidades de dominio (`Order`, `Product`) tienen ciclomática alta y cognitiva baja (muchas validaciones planas, fáciles de leer), mientras que los servicios (`ProductService`, `OrderService`) tienen las dos altas (sección 5.1).

Además, SonarCloud informa la ciclomática **por archivo**, pero el umbral de la guía es **por método**. Para cerrar esa brecha calculamos la ciclomática por método con un analizador basado en Roslyn, calibrado contra los totales por archivo de SonarCloud (diferencia de 0 o 1 punto en los cinco archivos más complejos).

### 3.3 Lead Time del tablero vs. Change Lead Time de DORA

| | Lead Time del tablero | Change Lead Time (DORA) |
|---|---|---|
| Nivel | Gestión (flujo de trabajo humano) | Entrega técnica (pipeline) |
| Desde | Creación de la tarjeta en el Backlog | Primer commit del PR |
| Hasta | Llegada de la tarjeta a Done | Fin del job `build-and-deploy` en Azure |
| Incluye la espera en el Backlog | Sí | No |
| Fuente | Actividad de Trello | API de GitHub Actions |

**Mapeo elegido: se reportan por separado y nunca se suman ni se comparan como si fueran lo mismo.** Justamente la diferencia entre los dos (días contra horas) es uno de los hallazgos del informe (sección 6).

### 3.4 Severidades de los issues

La consigna clasifica los code smells como Bloqueante, Crítica y Mayor; SonarCloud usa hoy la escala de impacto Blocker, High, Medium, Low e Info. **Mapeo elegido: Blocker = Bloqueante, High = Crítica, Medium = Mayor**, porque conserva el orden de gravedad y es el que ya usó el documento de TP5-02.

### 3.5 MTTR vs. Time to Restore Service

La consigna habla de *Time to Restore Service*; varias fuentes y el documento de TP5-04 usan la sigla MTTR (*Mean Time to Recovery*). Son la misma métrica DORA: el tiempo desde que el pipeline queda en rojo hasta el primer verde posterior. Usamos el nombre de la consigna y la sigla MTTR como abreviatura.

## 4. Matrices GQM

### 4.1 Matriz 1 · Calidad del producto

| Nivel | Formulación |
|---|---|
| **Meta · Propósito** | Mejorar la mantenibilidad y la testeabilidad |
| **Meta · Objeto** | Código fuente de la Web API .NET 8 (capas Api, Application, Domain y Data) |
| **Meta · Punto de vista** | Desarrolladores y responsables de calidad del equipo |
| **Meta · Contexto** | E-commerce brownfield, 4 integrantes, Sprints 1 a 4, análisis continuo en SonarCloud |
| **Q1** | ¿Qué servicios o métodos tienen una complejidad excesiva que dificulta probarlos y mantenerlos? |
| **Q2** | ¿En qué medida el código crítico está respaldado por pruebas automatizadas? |
| **Q3** | ¿Cuánta deuda técnica y duplicación acumulamos, y hay hallazgos que bloqueen una entrega? |

| Pregunta | Métrica | Tipo | Umbral objetivo |
|---|---|---|---|
| Q1 | Complejidad ciclomática por método | Directa | ≤ 10 por método |
| Q1 | Complejidad cognitiva por método | Directa | ≤ 15 por método (regla S3776 de SonarCloud) |
| Q2 | Cobertura compuesta de SonarCloud en los servicios críticos (`ProductService`, `OrderService`) | Derivada | ≥ 70 % |
| Q2 | Cobertura de condiciones (ramas) del proyecto | Derivada | ≥ 70 % |
| Q3 | Densidad de líneas duplicadas | Derivada | ≤ 5 % |
| Q3 | Technical Debt Ratio (SQALE) | Derivada | ≤ 5 % (rating A) |
| Q3 | Issues de severidad Blocker | Directa | 0 |

### 4.2 Matriz 2 · Calidad del proceso y de la entrega

| Nivel | Formulación |
|---|---|
| **Meta · Propósito** | Mejorar la previsibilidad y la fluidez de la entrega |
| **Meta · Objeto** | Proceso del equipo (tablero de Trello) y pipeline de CI/CD (GitHub Actions → Azure) |
| **Meta · Punto de vista** | Equipo Scrum (Product Owner y desarrolladores) |
| **Meta · Contexto** | Equipo universitario, sprints cortos ligados a las entregas de cada TP, despliegue automático a Azure App Service |
| **Q1** | ¿Qué tan estable y predecible es nuestra velocidad? |
| **Q2** | ¿Dónde se demoran las tarjetas: esperando, trabajándose o en revisión? |
| **Q3** | ¿Qué tan rápido y qué tan seguro desplegamos? |

| Pregunta | Métrica | Tipo | Umbral objetivo |
|---|---|---|---|
| Q1 | Coeficiente de variación de la velocidad entre sprints | Derivada | < 15 % (Kniberg) |
| Q1 | Ratio de cumplimiento (SP completados / SP comprometidos) | Derivada | ≥ 90 % |
| Q2 | Lead Time del tablero (mediana) | Derivada | ≤ 5 días |
| Q2 | Ratio T_calidad / Cycle Time | Derivada | ≤ 40 % |
| Q3 | Deployment Frequency | Derivada | ≥ 1 despliegue por semana (High) |
| Q3 | Change Lead Time (mediana) | Derivada | < 1 día |
| Q3 | Time to Restore Service (MTTR) | Derivada | < 1 día (High) |
| Q3 | Change Failure Rate | Derivada | ≤ 15 % |

> **Pendiente (Juan):** el umbral del Lead Time del tablero (≤ 5 días, una semana de trabajo) y el del ratio de cumplimiento (≥ 90 %) los propusimos nosotros porque la guía no los fija. Confirmarlos con el equipo o ajustarlos.
