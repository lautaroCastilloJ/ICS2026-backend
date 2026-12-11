## 8. Conclusiones

1. **Medir con propósito cambió la lectura de los números.** Sin GQM, el rating A de mantenibilidad, la duplicación del 2,7 % y el pipeline siempre verde se habrían leído como que estaba todo bien. Al preguntarnos para qué medíamos aparecieron las salvedades: la deuda está subestimada porque el modelo SQALE no cuenta las reglas externas, la duplicación está concentrada en un solo módulo y un pipeline sin fallas con el 38,6 % de condiciones cubiertas habla más de lo que el Quality Gate no ve que de la robustez del sistema.

2. **Los problemas de producto están localizados y son tratables.** No hay métodos ilegibles (ninguno supera la cognitiva de 15). Hay 4 métodos con demasiados caminos y un módulo con reglas copiadas. El plan PDCA ataca esos puntos con patrones concretos por 10 SP en total, una inversión que entra en un sprint con nuestra velocidad media de 18,7 SP.

3. **El equipo entrega rápido, pero el trabajo espera mucho antes de empezar.** La velocidad es estable (CV 13,5 %) y el pipeline está en categoría High. El cuello de botella no es técnico: la eficiencia de flujo es del 7,5 % y el Lead Time del tablero es unas 44 veces el Change Lead Time. La mejora de mayor impacto en el proceso es planificar y crear las tarjetas cerca del inicio de cada sprint, como ya se hizo en el Sprint 3.

4. **El Quality Gate tiene que crecer con el producto.** Hoy controla que las pruebas pasen, pero no la cobertura de condiciones, la duplicación ni los code smells del código nuevo, y por eso una corrección funcional pudo agregar 22 code smells sin que nada se pusiera en rojo. La fase *Act* del PDCA propone llevar esas condiciones al Quality Gate de SonarCloud y a la Definition of Done.

**Próximos pasos:** priorizar [TD-16], [TD-15] y [TD-17] en el próximo sprint, en ese orden; cerrar [TD-18]; crear una tarjeta de deuda técnica para fijar las acciones de `deploy.yml` por SHA y sacar los secretos de los bloques `run`; y repetir esta medición al cierre del sprint siguiente para completar la fase *Check*.

## 9. Enlaces y anexos

### 9.1 Enlaces de la entrega

| Recurso | Enlace |
|---|---|
| Dashboard de SonarCloud | https://sonarcloud.io/summary/overall?id=lautaroCastilloJ_ICS2026-backend |
| Tablero de Trello (Sprints 1 a 4) | https://trello.com/b/9MJlqhcF |
| Tabla de métricas DORA (TP5-04) | https://github.com/lautaroCastilloJ/ICS2026-backend/blob/development/docs/tp5/TP5-04-metricas-dora.md |
| Métricas de producto (TP5-02) | https://github.com/lautaroCastilloJ/ICS2026-backend/blob/development/docs/tp5/TP5-02-metricas-producto.md |
| Métricas de proceso (TP5-03) | https://github.com/lautaroCastilloJ/ICS2026-backend/blob/development/docs/tp5/TP5-03-metricas-proceso.md |
| Historial del pipeline (GitHub Actions) | https://github.com/lautaroCastilloJ/ICS2026-backend/actions/workflows/deploy.yml |
| Repositorio | https://github.com/lautaroCastilloJ/ICS2026-backend |

### 9.2 Tarjetas del plan de mejora

| Tarjeta | Enlace |
|---|---|
| [TD-15] Reducir la complejidad de ProductService | https://trello.com/c/jMVYggE5 |
| [TD-16] Simplificar OrderService y centralizar las transiciones de estado del pedido | https://trello.com/c/KAiSjMA4 |
| [TD-17] Unificar las reglas duplicadas de los validadores de producto | https://trello.com/c/vGdGXPwD |
| [TD-18] Revisar el issue Blocker de la clave JWT en SonarCloud | https://trello.com/c/TIfycnzr |

### 9.3 Anexo de capturas

Las capturas están en `docs/tp5/img/` del repositorio:

| Figura | Archivo | Sección |
|---|---|---|
| Resumen de SonarCloud | `00-overview.png` | 5.1 |
| Complejidad ciclomática y cognitiva por archivo | `01-ciclomatica.png`, `02-cognitiva.png` | 5.1 |
| Deuda técnica y severidades | `03-deuda.png`, `04-severidad-mantenibilidad.png`, `05-severidad-global.png` | 5.1 |
| Duplicación por archivo | `06-duplicacion.png` | 5.1, 7.4 |
| Cobertura en SonarCloud y en Coverlet | `07-cobertura-sonar.png`, `08a-coverlet-unit.png`, `08b-coverlet-integration.png` | 5.1 |
| Velocidad por sprint | `09-velocidad.png` | 5.2 |
| Cycle Time y T_calidad por tarjeta | `10-cycle-time.png` | 5.2, 6.2 |
| Historial de ejecuciones de `deploy.yml` | `11-actions-deploy.png` | 5.3 |

### 9.4 Método de cálculo de la complejidad por método

SonarCloud informa la complejidad ciclomática por archivo. La complejidad **por método** de las secciones 5.1 y 7 se calculó con un analizador basado en Roslyn (`Microsoft.CodeAnalysis.CSharp` 4.8), que suma 1 por cada método o accesor y 1 por cada `if`, `?:`, `case` o brazo de `switch`, bucle, `&&`, `||`, `??` y `?.`, incluidas las decisiones dentro de las lambdas. Calibrado contra SonarCloud, la diferencia por archivo es de 0 o 1 punto:

| Archivo | SonarCloud | Analizador Roslyn |
|---|---|---|
| `ProductService.cs` | 52 | 51 |
| `OrderService.cs` | 55 | 55 |
| `Order.cs` | 55 | 54 |
| `Product.cs` | 51 | 51 |
| `UserService.cs` | 25 | 25 |
