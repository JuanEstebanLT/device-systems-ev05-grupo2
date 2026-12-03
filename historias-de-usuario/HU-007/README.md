# HU-007 · Presentar navegación según permisos

**Device Systems · EV05 · Equipo 2**

Banco de diseño de pruebas basado en HU-007, RF-007 y RN-007. No corresponde a resultados de ejecución del producto.

| Control del banco | Valor |
|---|---|
| Versión del banco | 0.6 (ajustes de observaciones comunicadas para revisión cruzada) |
| Versión del producto | Pendiente de confirmar |
| Responsable de elaboración | Juan Esteban Lezcano Tejada |
| Revisor previsto | Manuela Córdoba Robledo |
| Última actualización documental | 02/12/2026 |
| Estado del artefacto | Diseño aprobado por Grupo 1 e integrado en main; ejecución pendiente |
| Estado de ejecución | No ejecutado |
| Issue | [#3](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/3) |

## Navegación del banco

- [Flujo metodológico](00_Flujo_metodologico.md) y [nomenclatura](00_Nomenclatura.md).

| Fase | Artefactos | Estado |
|---|---|---|
| 01 Preparación | [Análisis](01_Preparacion/1.1_Analisis_de_la_HU.md), [criterios](01_Preparacion/1.2_Criterios_de_aceptacion.md), [técnicas](01_Preparacion/1.3_Tipos_y_tecnicas_de_prueba.md), [escenarios](01_Preparacion/1.4_Escenarios_de_prueba.md) | Borrador elaborado |
| 02 Implementación | [Plan](02_Implementacion/2.1_Plan_de_pruebas.md), [matriz](02_Implementacion/2.2_Matriz_de_trazabilidad.md), [datos](02_Implementacion/2.3_Datos_de_prueba.md), [CSV](02_Implementacion/2.3_Datos_de_prueba.csv), [índice de casos y scripts](02_Implementacion/2.4_Casos_de_prueba/00_Indice_de_casos.md), [ambiente](02_Implementacion/2.6_Ambiente_de_pruebas.md), [revisión](02_Implementacion/2.7_Revision_por_pares.md) | Borrador elaborado; ambiente y confirmación de revisión pendientes |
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

La cobertura es provisional y no equivale a aceptación del producto. PA-01 a PA-03 siguen pendientes. Manuela confirmó en PR #14 el ajuste del informe 4.2 solicitado en PR #13. Las observaciones internas se atendieron en v0.4/v0.5 y Manuela aprobó v0.5 el 30/11. La regla 28 se traza a INT-NAV-004 sin sumar CA. v0.5 añade las variantes por fila de matriz, campo de incidencia, datos lógicos P01–P03 y precisión del script de visitante. v0.6 concreta el resultado observable y el registro de dirección de 009 y la restauración de E00 tras 005; no modifica el número de casos ni la cobertura. Pendiente confirmar revisión sobre v0.6.

## Convención de identificadores

| Artefacto | Formato | Ejemplo |
|---|---|---|
| Escenario | ESC-INT-NAV-NNN | ESC-INT-NAV-001 |
| Caso | INT-NAV-NNN | INT-NAV-001 |
| Script | SCR-INT-NAV-NNN | SCR-INT-NAV-001 |
| Dato | D-NNN y sufijo cuando aplica | D-006A |
| Incidencia | INC-INT-NAV-NNN | Se asigna cuando exista una incidencia real |

## Recorrido sugerido para revisión

Caso habitual: [INT-NAV-002](02_Implementacion/2.4_Casos_de_prueba/INT-NAV-002.md) y [script](02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-NAV-002.md), menú del usuario (CA-02). Excepción: [INT-NAV-009](02_Implementacion/2.4_Casos_de_prueba/INT-NAV-009.md) y [script](02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-NAV-009.md), acceso directo con rol insuficiente (CA-06, parcial). Propuesta alineada con el [PR #18](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/18); casos 005/006 quedan disponibles como recorrido alternativo de CA-04. No se acredita ejecución.

## Aclaraciones de diseño

[Contrato lógico y decisiones pendientes](02_Implementacion/2.8_Contrato_logico_y_pendientes.md). El diseño no afirma conocer rutas ni respuestas técnicas reales.

## Estado de los artefactos

Borrador → Revisado (tras 2.7) → Aprobado (aceptación del PO) → Obsoleto (si cambia la historia).

Fuentes de trabajo: *Historias de usuario de Device Systems*, pp. 14–15, 16–17 y 36–37; *Cómo presentar al cliente el diseño de pruebas*, guía de Sprint Review; plantilla del instructor adaptada al grupo.

## Cierre documental · 02/12/2026 (Colombia)

- Revisión interna registrada: Manuela, v0.5, 30/11; aprobación histórica, reemplazada por el commit con ajuste externo.
- Revisión externa del Grupo 1: Emmanuel Villa Valencia (@EmmanuelVilla12), 02/12/2026 17:38 COT, **APROBADA**, sobre [`78c4831`](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/78c483179d6b4d581f980f7baff43079dd91d816). Ver [conversación y aprobación del PR #14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14).
- Hallazgos y confirmación: Rechazo observable, dirección registrada y restauración de E00 confirmados. 6/7 completos propuestos; 1 parcial.
- Integración: [merge `d086831`](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/d08683128ad65aae420f61372f54ba56d8f859eb) en `main`. Las secciones anteriores conservan el historial del diseño y de las observaciones; este cierre actualiza sus estados.
- Alcance: aprobación del diseño documental, no aceptación del producto. Ninguna prueba ejecutada; PA y condiciones de ambiente siguen abiertas según los artefactos del banco.
