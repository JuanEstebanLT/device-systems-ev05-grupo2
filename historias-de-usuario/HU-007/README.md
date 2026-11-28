# HU-007 · Presentar navegación según permisos

**Device Systems · EV05 · Equipo 2**

Banco de diseño de pruebas basado en HU-007, RF-007 y RN-007. No corresponde a resultados de ejecución del producto.

| Control del banco | Valor |
|---|---|
| Versión del banco | 0.2 (borrador para revisión) |
| Versión del producto | Pendiente de confirmar |
| Responsable de elaboración | Juan Esteban Lezcano Tejada |
| Revisor previsto | Manuela Córdoba Robledo |
| Última actualización documental | 27/11/2026 |
| Estado del artefacto | Borrador; revisión independiente pendiente |
| Estado de ejecución | No ejecutado |
| Issue | [#3](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/3) |

## Navegación del banco

- [Flujo metodológico](00_Flujo_metodologico.md) y [nomenclatura](00_Nomenclatura.md).

| Fase | Artefactos | Estado |
|---|---|---|
| 01 Preparación | [Análisis](01_Preparacion/1.1_Analisis_de_la_HU.md), [criterios](01_Preparacion/1.2_Criterios_de_aceptacion.md), [técnicas](01_Preparacion/1.3_Tipos_y_tecnicas_de_prueba.md), [escenarios](01_Preparacion/1.4_Escenarios_de_prueba.md) | Borrador elaborado |
| 02 Implementación | [Plan](02_Implementacion/2.1_Plan_de_pruebas.md), [matriz](02_Implementacion/2.2_Matriz_de_trazabilidad.md), [datos](02_Implementacion/2.3_Datos_de_prueba.md), [CSV](02_Implementacion/2.3_Datos_de_prueba.csv), [índice de casos y scripts](02_Implementacion/2.4_Casos_de_prueba/00_Indice_de_casos.md), [ambiente](02_Implementacion/2.6_Ambiente_de_pruebas.md), [revisión](02_Implementacion/2.7_Revision_por_pares.md) | Borrador elaborado; ambiente y revisión pendientes |
| 03 Ejecución | [Preparación](03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md), [registro](03_Ejecucion/3.2_Registro_de_ejecucion.md) | Documentación preparada; no ejecutado |
| 04 Evaluación | [Incidencias](04_Evaluacion/4.1_Gestion_de_incidencias.md), [informe](04_Evaluacion/4.2_Informe_de_resultados.md), [mejora continua](04_Evaluacion/4.3_Plan_de_mejora_continua.md) | Evaluación documental; sin resultados observados |

## Cobertura prevista

| Medida | Valor |
|---|---|
| Criterios de aceptación | 7 |
| Casos y scripts manuales | 13 de cada tipo |
| Variantes de datos ficticios | 31 |
| Criterios asociados a casos | 7/7 (100 %) |
| Recorrido completo propuesto | 6/7 (85,7 %) |
| Parcial | 1/7 (14,3 %): CA-HU-007-06 |
| RNF | 2 con recorrido completo propuesto; RNF-002 parcial |
| Casos ejecutados | 0/13 |

La cobertura es provisional y no equivale a aceptación del producto. PA-01 a PA-03 y revisión del banco siguen pendientes. La observación del PR #13 sobre criterios faltantes en 4.2 se atendió; falta verificar el ajuste en revisión.

## Convención de identificadores

| Artefacto | Formato | Ejemplo |
|---|---|---|
| Escenario | ESC-INT-NAV-NNN | ESC-INT-NAV-001 |
| Caso | INT-NAV-NNN | INT-NAV-001 |
| Script | SCR-INT-NAV-NNN | SCR-INT-NAV-001 |
| Dato | D-NNN y sufijo cuando aplica | D-006A |
| Incidencia | INC-INT-NAV-NNN | Se asigna cuando exista una incidencia real |

## Recorrido sugerido para revisión

Caso habitual: [INT-NAV-005](02_Implementacion/2.4_Casos_de_prueba/INT-NAV-005.md) y [script](02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-NAV-005.md), eliminación confirmada de un equipo ficticio sin préstamos. Excepción: [INT-NAV-006](02_Implementacion/2.4_Casos_de_prueba/INT-NAV-006.md) y [script](02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-NAV-006.md), equipo con historial. Ambos se vinculan al CA-HU-007-04; el recorrido es una explicación del diseño, no una demostración ejecutada. Selección final de la HU para el Sprint Review a acordar con el equipo.

## Estado de los artefactos

Borrador → Revisado (tras 2.7) → Aprobado (aceptación del PO) → Obsoleto (si cambia la historia).

Fuentes de trabajo: *Historias de usuario de Device Systems*, pp. 13–14, 15–16 y 35–36; *Cómo presentar al cliente el diseño de pruebas*, guía de Sprint Review; plantilla del instructor adaptada al grupo.
