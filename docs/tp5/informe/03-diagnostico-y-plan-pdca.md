## 7. Diagnóstico y plan de mejora (PDCA)

### 7.1 Criterio de selección

Se eligieron los tres componentes que **incumplen más umbrales a la vez** de la Matriz GQM 1 y que además están en el camino crítico del negocio (alta de productos y compra). Fuente: análisis de SonarCloud del 11/12/2026 (commit `d760a22`, rama `development`) y complejidad ciclomática por método calculada con Roslyn (ver 3.2).

| Componente | CC por método > 10 | Cobertura compuesta | Cobertura de condiciones | Duplicación | Code smells |
|---|---|---|---|---|---|
| `ProductService` | 1 (`GetPagedAsync` = 17) | 53,5 % | 37,5 % | 15,3 % | 36 |
| `OrderService` + `Order` | 3 (`GetPagedAsync` = 28, `CreateOrderAsync` = 12, `Order.ChangeStatus` = 11) | 39,8 % / 44,0 % | 29,7 % / 26,7 % | 0 % | 44 / 3 |
| Validadores de `Product` | 0 | 64,9 % / **0 %** | 0 % / 0 % | **77,2 % / 76,0 %** | 0 |

Ningún método del proyecto supera la complejidad **cognitiva** de 15: SonarCloud no reporta la regla S3776 en ningún archivo. Los valores altos por archivo (49 en `ProductService`, 41 en `OrderService`) son la **suma** de varios métodos medianos, no un método ilegible. Eso orienta la refactorización hacia **extraer y reutilizar** más que hacia reescribir.

---

### 7.2 Componente 1 · `ProductService`

**Hallazgo**

- Complejidad del archivo: ciclomática **52** y cognitiva **49**, la cognitiva más alta del proyecto.
- Por método: `GetPagedAsync` (línea 243) tiene **CC 17**; `CreateAsync` (26) y `UpdateAsync` (155) tienen 9 cada uno, y `GetAllAsync` (86) tiene 8.
- **Duplicación 15,3 % (48 líneas):** el bloque que detecta conflictos de SKU y de código interno (activo o inactivo, cuatro excepciones distintas) está copiado en `CreateAsync` y `UpdateAsync`. El filtro de búsqueda por SKU, código interno y nombre también está repetido en `GetAllAsync` y `GetPagedAsync`.
- **Code smells:** 36. Los 22 de las líneas 96–101 y 264–269 son de las reglas **CA1304, CA1311 y CA1862** (Roslyn, severidad Medium = Mayor): `ToLower()` depende de la cultura del servidor y conviene una comparación con `StringComparison`. Esas líneas son la búsqueda sin distinguir mayúsculas que se corrigió en la TP4-02 (ver 6.5).
- **Cobertura:** 53,5 % compuesta y 37,5 % de condiciones; quedan **45 condiciones sin cubrir**.

**Impacto y riesgo**

- **Analizabilidad baja:** para entender una regla de alta hay que leer cuatro ramas de conflicto que también existen, con pequeñas variaciones, en la modificación.
- **Regresiones:** un cambio en la regla de unicidad del SKU hay que hacerlo dos veces. Con el 37,5 % de condiciones cubiertas, olvidarse de una de las dos copias tiene buena probabilidad de no ser detectado por los tests.
- **Portabilidad de la búsqueda:** el comportamiento de `ToLower()` cambia según la cultura (el caso típico es la "I" turca), así que la búsqueda podría dar resultados distintos según el servidor.

**Propuesta de refactorización**

1. **Extract Method** del bloque de conflictos a `EnsureSkuAndInternalCodeAreUnique(sku, internalCode, excludeId)`, usado por el alta y la modificación. Elimina la duplicación del archivo.
2. **Specification** (o métodos de extensión sobre `IQueryable<Product>`) para los filtros: `WithStatus(status)` y `MatchingSearch(term)`, reutilizados por `GetAllAsync` y `GetPagedAsync`. La estrategia sin distinguir mayúsculas queda definida en un solo lugar; si EF Core no traduce la sobrecarga con `StringComparison`, la supresión de CA1862 se documenta ahí con su justificación.
3. **Guard Clauses + Extract Method** para la normalización de la paginación (`NormalizePaging(pageNumber, pageSize)`), compartida con `OrderService`.

**Estimación:** 3 SP · Tarjeta del backlog: [[TD-15] Reducir la complejidad de ProductService](https://trello.com/c/jMVYggE5)

**Ciclo PDCA**

| Fase | Acción |
|---|---|
| **Plan** | Meta: ningún método de `ProductService` con CC > 10; duplicación del archivo = 0 %; cobertura de condiciones del archivo ≥ 70 %. Tarea: [TD-15], 3 SP. |
| **Do** | Refactorizar en la rama `refactor/TD-15-product-service`, sin cambiar el comportamiento: las 11 pruebas unitarias y las 11 de integración actuales tienen que seguir en verde. Agregar pruebas para las ramas de conflicto de `UpdateAsync` y los filtros de estado de `GetPagedAsync`. |
| **Check** | Volver a correr SonarCloud y comparar: CC de `GetPagedAsync` (17 → ≤ 10), duplicación (15,3 % → 0 %), condiciones cubiertas (37,5 % → ≥ 70 %), code smells CA1304/CA1311/CA1862 (22 → 0 o suprimidos con justificación). |
| **Act** | Si se cumple, agregar al Quality Gate de SonarCloud la condición "duplicación en código nuevo ≤ 3 %" y a la DoD "ningún método nuevo o modificado con CC > 10". |

---

### 7.3 Componente 2 · `OrderService` + entidad `Order`

**Hallazgo**

- `OrderService`: ciclomática **55**, cognitiva **41**.
- **`GetPagedAsync` (línea 182) tiene CC 28, el método más complejo del proyecto.** Encadena cuatro filtros opcionales y tiene **dos predicados de búsqueda casi idénticos**, uno para el cliente y otro para el administrador, con 6 y 7 condiciones `||` cada uno.
- `CreateOrderAsync` (línea 38) tiene **CC 12** y mezcla, en un solo método, la validación del cliente, la existencia y el estado de cada producto, el control de stock, la creación de la orden y el descuento de stock.
- `Order.ChangeStatus` (línea 115) tiene **CC 11**: las transiciones permitidas están en un `switch` con guardas de estados finales.
- **Code smells:** 44 en `OrderService`. Hay 40 de CA1304, CA1311 y CA1862 en los predicados de búsqueda (líneas 206–237), 2 de RCS1199 ("null check innecesario", líneas 245–246), 1 de RCS1146 ("usar acceso condicional", línea 40) y 1 de RCS1077 ("optimizar llamada LINQ", línea 258). `Order` suma 3 de RCS1170.
- **Cobertura:** es la más baja de los servicios críticos: **39,8 % compuesta y 29,7 % de condiciones (45 sin cubrir)**. `Order` tiene 26,7 % de condiciones.

**Impacto y riesgo**

- La lógica de **pedidos y de stock está acoplada**: un error en `CreateOrderAsync` puede dejar una orden inconsistente y, a la vez, afectar el inventario. La atomicidad está bien resuelta (un único `SaveChanges`, verificado en la TP4-02), pero la legibilidad no.
- Cambiar qué campos se buscan obliga a tocar dos predicados que ya difieren en el orden de las condiciones. Es fácil que diverjan sin que nadie lo note.
- Con el 70 % de las condiciones sin probar, el servicio que mueve el dinero y el stock es el que tiene menos red de seguridad.

**Propuesta de refactorización**

1. **Extract Method** en `GetPagedAsync`: `ApplyStatusFilter`, `ApplyCustomerFilter` y `ApplySearch`. Un único **Specification** de búsqueda (`OrderSearchSpecification`) recibe si incluye el nombre del cliente, en lugar de dos predicados copiados. La paginación usa el `NormalizePaging` compartido con `ProductService`.
2. **Servicio de dominio** para la disponibilidad de stock (por ejemplo `StockAvailabilityPolicy`), que `CreateOrderAsync` invoca. El método queda como orquestador: validar cliente → resolver productos → verificar stock → crear orden → persistir.
3. En `Order`, reemplazar el `switch` de transiciones por una **tabla de transiciones** (`Dictionary<OrderStatus, OrderStatus[]>`). El **patrón State** completo queda como opción si cada estado empieza a tener comportamiento propio: hoy, con 5 estados y transiciones sin lógica asociada, una tabla resuelve la complejidad sin agregar 5 clases.

**Estimación:** 5 SP · Tarjeta del backlog: [[TD-16] Simplificar OrderService y centralizar las transiciones de estado del pedido](https://trello.com/c/KAiSjMA4)

**Ciclo PDCA**

| Fase | Acción |
|---|---|
| **Plan** | Meta: ningún método de `OrderService` ni de `Order` con CC > 10; cobertura de condiciones de `OrderService` ≥ 70 %. Tarea: [TD-16], 5 SP. |
| **Do** | Refactorizar en la rama `refactor/TD-16-order-service`. Antes de tocar el código, agregar pruebas de caracterización de `GetPagedAsync` (cliente y administrador, cada filtro) y de cada transición válida e inválida de `Order`, para que el refactor quede protegido. |
| **Check** | Comparar en SonarCloud: CC de `GetPagedAsync` (28 → ≤ 10 por método extraído), `CreateOrderAsync` (12 → ≤ 10), `ChangeStatus` (11 → ≤ 10), condiciones cubiertas (29,7 % → ≥ 70 %). Correr la suite de integración y el E2E del flujo de compra. |
| **Act** | Exigir en la DoD de las tarjetas que tocan servicios críticos una cobertura de condiciones ≥ 70 % en el código nuevo, y agregarlo como condición del Quality Gate. |

---

### 7.4 Componente 3 · Validadores de `Product`

**Hallazgo**

- `ProductRequestValidator` tiene **77,2 %** de líneas duplicadas (44 líneas) y `ProductUpdateRequestValidator` **76,0 %** (38 líneas): **6 de las 7 reglas** (`Sku`, `InternalCode`, `Name`, `Description`, `CurrentUnitPrice` e `ImageUrl`) son idénticas en los dos archivos.
- La única diferencia real es la regla de stock: el alta exige `StockQuantity > 0` (agregado en la TP4-02) y la modificación acepta `>= 0`. Es una diferencia **intencional**, porque un producto existente puede quedarse sin stock, pero hoy no se distingue de las seis reglas copiadas.
- No hay un code smell asociado a una regla: SonarCloud lo informa como **bloques duplicados** (métrica de duplicación), no como issue.
- **Cobertura:** `ProductUpdateRequestValidator` tiene **0 %**; ninguna prueba lo ejecuta. Los dos validadores tienen 0 % de condiciones cubiertas.

**Impacto y riesgo**

- Si cambia una regla compartida (por ejemplo, el formato del SKU) y se actualiza un solo archivo, el sistema queda **inconsistente**: un producto se podría crear con un SKU que después no se puede modificar, o al revés.
- Como el validador de modificación no tiene pruebas, esa divergencia **no la detectaría el Quality Gate**.

**Propuesta de refactorización**

- **Validador base** con las reglas comunes, incorporado con `Include()` de FluentValidation, o una clase abstracta `ProductRulesValidator<T>` sobre una interfaz común de los dos DTOs. Cada validador concreto declara solo lo que le es propio: la regla de stock. Así la diferencia intencional queda explícita y visible.

**Estimación:** 2 SP · Tarjeta del backlog: [[TD-17] Unificar las reglas duplicadas de los validadores de producto](https://trello.com/c/vGdGXPwD)

**Ciclo PDCA**

| Fase | Acción |
|---|---|
| **Plan** | Meta: duplicación de los validadores = 0 %; cobertura de condiciones de los dos validadores ≥ 70 %. Tarea: [TD-17], 2 SP. |
| **Do** | Extraer las reglas comunes en la rama `refactor/TD-17-validadores-producto` y agregar pruebas unitarias de los dos validadores, con `TestValidate` de FluentValidation, incluida la diferencia de la regla de stock. |
| **Check** | Comparar en SonarCloud: duplicación de los validadores (77,2 % / 76,0 % → 0 %), cobertura de `ProductUpdateRequestValidator` (0 % → ≥ 70 %), duplicación global (2,7 % → menor). |
| **Act** | Regla de equipo en la DoD: "toda regla de validación nueva se declara una sola vez y se reutiliza". |

---

### 7.5 Fuera del top 3: el Blocker de seguridad

SonarCloud marca 1 issue **Blocker**, la regla S6781 "JWT secret keys should not be disclosed", en `JwtTokenService.cs`, línea 25. Revisando el código, **la clave no está escrita en el repositorio**: se lee de la configuración (`Jwt:Key`), que en desarrollo viene de User Secrets y en producción de variables de entorno de Azure. Es probable que sea un **falso positivo** de la regla, que detecta el patrón "clave leída de `IConfiguration`" sin poder ver el origen.

No se incluye en el top 3 porque su remediación no es una refactorización, pero no se puede ignorar: queda en [[TD-18] Revisar el issue Blocker de la clave JWT en SonarCloud](https://trello.com/c/TIfycnzr) para confirmarlo y cerrarlo en SonarCloud con la justificación documentada.

Los otros 7 issues de seguridad (rating E) **no están en el código de la API**: 6 son del propio pipeline `deploy.yml`, por acciones sin fijar a un SHA (S7637) y secretos expandidos dentro de bloques `run` (S7636), y 1 es una expresión regular sin *timeout* en `Address.cs` (S6444). Se retoman en la relación entre ejes (6.4).

### 7.6 Resumen del plan

| Prioridad | Componente | Patrón principal | SP | Tarjeta | Métrica de éxito |
|---|---|---|---|---|---|
| 1 | `OrderService` + `Order` | Extract Method + Specification + servicio de dominio + tabla de transiciones | 5 | TD-16 | CC ≤ 10 por método, condiciones ≥ 70 % |
| 2 | `ProductService` | Extract Method + Specification + Guard Clauses | 3 | TD-15 | CC ≤ 10 por método, duplicación 0 % |
| 3 | Validadores de `Product` | Validador base con `Include()` | 2 | TD-17 | Duplicación 0 %, cobertura ≥ 70 % |
| — | `JwtTokenService` (seguridad) | Revisión y cierre justificado | — | TD-18 | 0 Blocker |
| | **Total** | | **10 SP** | | |

`OrderService` va primero, aunque la guía lo propone segundo: tiene el método más complejo del proyecto (CC 28) y la cobertura de condiciones más baja (29,7 %), y es el que maneja pedidos y stock. Con una velocidad media de 18,7 SP por sprint (sección 5.2), los 10 SP del plan entran en un sprint sin desplazar todo el trabajo funcional.
