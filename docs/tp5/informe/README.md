# Borrador del Informe Técnico Integrador (TP5-05)

Borrador en Markdown del informe que se entrega como `docs/tp5/Informe-TP5.pdf`. Está dividido en un archivo por paso de la guía de la tarjeta, para commitear cada paso por separado.

| Archivo | Secciones del informe | Paso de la guía | CA |
|---|---|---|---|
| `01-introduccion-y-marco-teorico.md` | 0 Carátula, 1 Introducción, 2 Marco teórico | 1 | — |
| `02-terminologia-y-gqm.md` | 3 Terminología, 4 Matrices GQM | 1 | CA1, CA5 |
| `03-diagnostico-y-plan-pdca.md` | 7 Diagnóstico y plan PDCA | 2 | CA3 |
| `04-resultados-y-relacion-entre-ejes.md` | 5 Resultados por eje, 6 Relación entre ejes | 3 | CA2 |
| `05-conclusiones-y-enlaces.md` | 8 Conclusiones, 9 Enlaces y anexos | 3 y 4 | CA4 |

El orden de lectura del PDF es el de las secciones (0 a 9): la sección 7 va después de la 6, aunque su archivo se numere 03.

## Pendientes antes de armar el PDF

- [x] Completar los integrantes con sus legajos en la carátula (`01`).
- [x] Confirmar los dos umbrales propuestos por el equipo: Lead Time del tablero ≤ 5 días y ratio de cumplimiento ≥ 90 % (`02`, sección 4.2).
- [x] Revisar la redacción y ajustarla a nuestras palabras.
- [x] No usar `img/12-clt-ejemplo.png` como evidencia del Change Lead Time: la captura muestra la lista de PRs, no los commits ni el job de deploy (observado en la revisión del PR #17).

## Armado del PDF (paso 4 de la guía)

1. Crear el documento (Word o Google Docs) con la carátula y el índice.
2. Pegar las secciones en orden (0 a 9) y unificar el estilo de títulos y tablas.
3. Insertar los gráficos `09-velocidad.png` y `10-cycle-time.png`, y las capturas de SonarCloud que hagan falta (tabla 9.3).
4. Verificar que los enlaces de la sección 9 se puedan clickear.
5. Exportar como `Informe-TP5.pdf` y copiarlo a `docs/tp5/`.
