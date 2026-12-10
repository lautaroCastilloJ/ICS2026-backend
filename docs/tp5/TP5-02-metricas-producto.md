# TP5-02 · Métricas de producto en SonarCloud

> Fuente: SonarCloud, proyecto `lautaroCastilloJ_ICS2026-backend`, rama `development`, análisis del commit `18bf1d12` (merge del PR #13, 07/12/2026).
> Alcance: 3,4k líneas de código C#. Quedan excluidos `bin/`, `obj/` y `Migrations/` (TP5-01, CA3).

![Overview de development](img/00-overview.png)

| Dimensión | Valor | Rating |
|---|---|---|
| Seguridad | 8 issues abiertos | E |
| Fiabilidad | 2 issues abiertos | C |
| Mantenibilidad | 245 issues abiertos | A |
| Cobertura | 55,8 % (sobre 2,2k líneas a cubrir) | — |
| Duplicación | 2,7 % (sobre 4,8k líneas) | — |
| Quality Gate | Passed | — |

## 1. Complejidad: Ciclomática (McCabe) vs. Cognitiva (CA1)

![Complejidad ciclomática por archivo](img/01-ciclomatica.png)
![Complejidad cognitiva por archivo](img/02-cognitiva.png)

Totales del proyecto: Ciclomática **597**, Cognitiva **219**.

| # | Archivo | Capa | Ciclomática | Cognitiva | Cognitiva / Ciclomática |
|---|---|---|---|---|---|
| 1 | `ProductService.cs` | Application | 52 | 49 | 0,94 |
| 2 | `OrderService.cs` | Application | 55 | 41 | 0,75 |
| 3 | `Order.cs` | Domain | 55 | 14 | 0,25 |
| 4 | `Product.cs` | Domain | 51 | 14 | 0,27 |
| 5 | `UserService.cs` | Data | 25 | 18 | 0,72 |

**Interpretación**

- **Testeabilidad (Ciclomática):** mide la cantidad de caminos independientes, es decir, el mínimo de casos de prueba necesarios para cubrir todas las ramas. Las cuatro primeras clases superan los 50 caminos.
- **Legibilidad (Cognitiva):** penaliza el anidamiento y los saltos de flujo, es decir, cuánto cuesta entender el código.
- **Entidades de dominio (`Order`, `Product`):** tienen una ciclomática alta pero una cognitiva baja (ratio ≈ 0,25). Son muchas validaciones planas (guard clauses) en el mismo nivel: dan muchos caminos que probar, pero son fáciles de leer. No son prioridad de refactorización.
- **Servicios de aplicación (`ProductService`, `OrderService`):** las dos métricas son altas (ratio 0,75–0,94). Concentran lógica anidada, así que son difíciles de probar y de leer a la vez. **Son los candidatos a refactorizar** en el plan PDCA de la TP5-05.


## 2. Deuda técnica (CA2)

![Deuda técnica, código total](img/03-deuda.png)
![Severidad de los code smells](img/04-severidad-mantenibilidad.png)
![Severidad de todos los issues](img/05-severidad-global.png)

| Métrica (código total) | Valor |
|---|---|
| Deuda técnica (SQALE) | 0 min |
| Technical Debt Ratio | 0,0 % |
| Rating de mantenibilidad | A |
| Code smells abiertos | 245 |

| Severidad (taxonomía de la cátedra → SonarCloud) | Code smells | Todos los issues |
|---|---|---|
| Bloqueante → Blocker | 0 | 1 |
| Crítica → High | 0 | 3 |
| Mayor → Medium | 245 | 250 |
| Menor → Low | 0 | 1 |
| Info | 0 | 0 |

**Interpretación: discrepancia del modelo SQALE**

- La deuda figura en **0 min** con **245 code smells**. No es un error de carga: los 245 vienen de los analizadores de **Roslyn y Roslynator** (por ejemplo CA1848, "usar delegados `LoggerMessage`"), que SonarCloud importa como *issues externos*.
- SQALE calcula la deuda sumando el costo de remediación de cada regla. Las reglas externas no traen ese costo, así que suman 0. Por eso el Debt Ratio da 0 % y el rating da **A**, aunque existan 245 hallazgos.
- Las reglas propias de SonarCloud para C# no encontraron code smells. El esfuerzo de **2 h 41 min** que muestra la pestaña Issues corresponde a los 10 issues de **seguridad (8)** y **fiabilidad (2)**.
- **Conclusión:** el rating A sobreestima la mantenibilidad, porque el modelo de costos no cubre todas las reglas activas. Como indicador de deuda real conviene usar la **cantidad de code smells por regla**, además de la deuda en horas.
- **Hallazgo crítico (fuera de mantenibilidad):** el único **Blocker** es de seguridad, "JWT secret keys should not be disclosed", en `JwtTokenService.cs` (línea 25). Es candidato prioritario del plan PDCA (TP5-05).

## 3. Duplicación (CA3)

![Duplicación por archivo](img/06-duplicacion.png)

| Métrica (código total) | Valor |
|---|---|
| Densidad de duplicación | **2,7 %** (umbral: 5 %) → **cumple** |
| Líneas duplicadas | 130 |
| Bloques duplicados | 6 |
| Archivos con duplicación | 3 |

| Archivo | Densidad | Líneas duplicadas |
|---|---|---|
| `Validators/ProductRequestValidator.cs` | 77,2 % | 44 |
| `Validators/ProductUpdateRequestValidator.cs` | 76,0 % | 38 |
| `Services/ProductService.cs` | 15,3 % | 48 |

**Interpretación**

- El proyecto cumple el umbral con holgura, pero la duplicación **no está distribuida**: el 100 % se concentra en 3 archivos del módulo Productos.
- Los dos validadores de FluentValidation repiten las mismas reglas (SKU, código interno, nombre…) para el alta (`ProductRequest`) y la modificación (`ProductUpdateRequest`). Un cambio de regla de negocio, como el formato del SKU, hay que hacerlo dos veces, con el riesgo de que las validaciones del alta y de la modificación diverjan. Refactor propuesto: extraer las reglas comunes a un validador compartido y reutilizarlo con `Include()`.
- `ProductService.cs` vuelve a aparecer: ya era el archivo con mayor complejidad cognitiva (CA1). La coincidencia de las dos métricas lo confirma como el componente prioritario para refactorizar.
- Contexto: antes de excluir `Migrations/`, la duplicación global era 4,6 % (análisis automático inicial). La exclusión del código generado bajó la métrica a 2,7 %.

## 4. Cobertura: Coverlet vs. SonarCloud (CA4)

![Cobertura en SonarCloud](img/07-cobertura-sonar.png)
![Coverlet · UnitTests](img/08a-coverlet-unit.png)
![Coverlet · IntegrationTests](img/08b-coverlet-integration.png)

Comando usado para Coverlet (rama `development`, sin los tests que requieren SQL Server):

```
dotnet test Dsw2025Tpi.sln --filter "Category!=RequiresSqlServer" /p:CollectCoverage=true /p:CoverletOutputFormat=opencover -tl:off
```

| Fuente | Líneas | Ramas / condiciones | Compuesta |
|---|---|---|---|
| Coverlet · `UnitTests` (total) | 32,93 % | 27,10 % | — |
| Coverlet · `IntegrationTests` (total) | 25,86 % | 37,93 % | — |
| **SonarCloud** (ambos reportes) | **59,3 %** (1.284 / 2.167) | **38,6 %** (167 / 433) | **55,8 %** |

Fórmula de SonarCloud:

```
Coverage = (condiciones cubiertas + líneas cubiertas) / (condiciones totales + líneas totales)
         = (167 + 1.284) / (433 + 2.167) = 1.451 / 2.600 = 55,8 %
```

**Interpretación: por qué los números difieren**

1. **Unión de reportes.** Coverlet informa cada proyecto de pruebas por separado. SonarCloud junta los dos `coverage.opencover.xml`: una línea cuenta como cubierta si la ejecuta cualquiera de las dos suites. Por eso el resultado combinado (59,3 %) supera a cada parte (≈ 26–33 %).
2. **Alcance distinto.** Coverlet mide todo el ensamblado, incluido `Migrations/`, y eso hunde a `Dsw2025Tpi.Data` a 11,08 % de líneas. SonarCloud excluye ese código generado (TP5-01, CA3), así que el denominador es más chico y representativo.
3. **Ramas no cubiertas.** La cobertura compuesta suma las condiciones. Hay **266 de 433 condiciones sin cubrir**, así que el 38,6 % de condiciones baja el 59,3 % de líneas al 55,8 % final. Hay caminos de `if`/`switch` que ningún test recorre, sobre todo los casos de error.
4. **Archivos con 0 %.** Excepciones de dominio, DTOs, validadores de usuarios y `AdminUsersController` no tienen ninguna prueba. Son candidatos para subir la cobertura de forma barata.

## 5. Trazabilidad de evidencias (CA5)

| Valor | Captura |
|---|---|
| Resumen general (ratings, cobertura, duplicación) | `img/00-overview.png` |
| Complejidad ciclomática por archivo | `img/01-ciclomatica.png` |
| Complejidad cognitiva por archivo | `img/02-cognitiva.png` |
| Deuda técnica y Debt Ratio | `img/03-deuda.png` |
| Severidad de los code smells | `img/04-severidad-mantenibilidad.png` |
| Severidad de todos los issues | `img/05-severidad-global.png` |
| Duplicación por archivo | `img/06-duplicacion.png` |
| Cobertura de SonarCloud | `img/07-cobertura-sonar.png` |
| Cobertura de Coverlet | `img/08a-coverlet-unit.png`, `img/08b-coverlet-integration.png` |
