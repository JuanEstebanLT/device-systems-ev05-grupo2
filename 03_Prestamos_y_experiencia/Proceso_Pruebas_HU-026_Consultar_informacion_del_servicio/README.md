# HU-026 · Consultar información del servicio

**Device Systems · EV05 · Equipo 2**

Banco de diseño de pruebas basado en HU-026 y RF-026. No corresponde a resultados de ejecución del producto.

| Control del banco | Valor |
|---|---|
| Versión del banco | 0.4 (autoinspección de trazabilidad; nueva revisión pendiente) |
| Versión del producto | Pendiente de confirmar |
| Responsable de elaboración | Juan Esteban Lezcano Tejada |
| Revisor previsto | Diego Bermúdez |
| Última actualización documental | 28/11/2026 |
| Estado del artefacto | Diseño aprobado por Grupo 1 e integrado en main; ejecución pendiente |
| Estado de ejecución | No ejecutado |
| Issue | [#5](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/5) |

## Navegación del banco

- [Flujo metodológico](00_Flujo_metodologico.md) y [nomenclatura](00_Nomenclatura.md).

| Fase | Artefactos | Estado |
|---|---|---|
| 01 Preparación | [Análisis](01_Preparacion/1.1_Analisis_de_la_HU.md), [criterios](01_Preparacion/1.2_Criterios_de_aceptacion.md), [técnicas](01_Preparacion/1.3_Tipos_y_tecnicas_de_prueba.md), [escenarios](01_Preparacion/1.4_Escenarios_de_prueba.md) | Borrador elaborado |
| 02 Implementación | [Plan](02_Implementacion/2.1_Plan_de_pruebas.md), [matriz](02_Implementacion/2.2_Matriz_de_trazabilidad.md), [datos](02_Implementacion/2.3_Datos_de_prueba.md), [CSV](02_Implementacion/2.3_Datos_de_prueba.csv), [índice de casos y scripts](02_Implementacion/2.4_Casos_de_prueba/00_Indice_de_casos.md), [ambiente](02_Implementacion/2.6_Ambiente_de_pruebas.md), [revisión](02_Implementacion/2.7_Revision_por_pares.md) | Borrador elaborado; ambiente, confirmación de v0.4 y revisión externa pendientes |
| 03 Ejecución | [Preparación](03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md), [registro](03_Ejecucion/3.2_Registro_de_ejecucion.md) | Documentación preparada; no ejecutado |
| 04 Evaluación | [Incidencias](04_Evaluacion/4.1_Gestion_de_incidencias.md), [informe](04_Evaluacion/4.2_Informe_de_resultados.md), [mejora continua](04_Evaluacion/4.3_Plan_de_mejora_continua.md) | Evaluación documental; sin resultados observados |

## Cobertura prevista

| Medida | Valor |
|---|---|
| Criterios de aceptación | 5 |
| Casos y scripts manuales | 10 de cada tipo |
| Variantes de datos ficticios | 19 |
| Criterios asociados a casos | 5/5 (100 %) |
| Diseño completo propuesto | 3/5 (60 %) |
| Parcial | 2/5 (40 %): CA-HU-026-01 y CA-HU-026-05 |
| RNF con recorridos asociados | RNF-001, RNF-005, RNF-006 y RNF-008 |
| Casos ejecutados | 0/10 |

La cobertura es provisional. PA-01 a PA-04, contrato y ambiente pendientes. El informe 4.2 incluye los cinco CA. Diego aprobó el diseño v0.3 en [PR #15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/15), manteniendo CA-01 y CA-05 parciales. Su observación no bloqueante exige resolver las PA antes de ejecutar; no equivale a aceptación del producto ni sustituye la revisión externa. Los límites oficiales son 5, 3, 30 y 10 solicitudes por minuto para ingreso, registro, consulta de usuarios y creación de préstamos, respectivamente. Las versiones, identificadores y tiempos de referencia son ficticios.

## Convención de identificadores

| Artefacto | Formato | Ejemplo |
|---|---|---|
| Escenario | ESC-INT-SER-NNN | ESC-INT-SER-001 |
| Caso | INT-SER-NNN | INT-SER-001 |
| Script | SCR-INT-SER-NNN | SCR-INT-SER-001 |
| Dato | D-NNN con sufijo cuando aplica | D-006A |
| Incidencia | INC-INT-SER-NNN | Asignar solo ante incidencia real |

## Recorrido sugerido para revisión

Caso habitual: [INT-SER-001](02_Implementacion/2.4_Casos_de_prueba/INT-SER-001.md) y [script](02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-SER-001.md), consulta completa (CA-01). Excepción: [INT-SER-004](02_Implementacion/2.4_Casos_de_prueba/INT-SER-004.md) y [script](02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-SER-004.md), fallo con respuesta (CA-04). Explicar el oráculo y la evidencia prevista, incluyendo el contrato pendiente; no simular resultados reales. Selección final de la HU para Sprint Review por acordar.

## Aclaraciones de diseño

[Contrato lógico y decisiones pendientes](02_Implementacion/2.8_Contrato_logico_y_pendientes.md). Los campos conceptuales no equivalen a nombres de una API real.

## Estado de los artefactos

Borrador → Revisado (tras 2.7) → Aprobado (aceptación del PO) → Obsoleto (si cambia la historia).

Fuentes de trabajo: *Historias de usuario de Device Systems*, pp. 54–55 y 58–59; guía de Sprint Review del diseño de pruebas; plantilla del instructor adaptada al equipo.

## Cierre documental · 02/12/2026 (Colombia)

- Revisión interna registrada: Diego aprobó v0.4, 01/12.
- Revisión externa del Grupo 1: Jhon Cardona (@jhoncardona-dev), 02/12/2026 22:17 COT, **APROBADA**, sobre [`27338da`](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/27338dade17cc0198bb60ecd3bfd365cd0bdb61e). Ver [conversación y aprobación del PR #15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/15).
- Hallazgos y confirmación: Aprobación documental; CA-01/05 parciales. Observación no bloqueante: PA-02, precisar salida observable por campo omitido en INT-SER-010/SCR-INT-SER-010 cuando PO responda. 3/5 completos propuestos.
- Integración: [merge `446f810`](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/446f81050decc0a96c2dd446f7a1c9bbdfc48cb9) en `main`. Las secciones anteriores conservan el historial del diseño y de las observaciones; este cierre actualiza sus estados.
- Alcance: aprobación del diseño documental, no aceptación del producto. Ninguna prueba ejecutada; PA y condiciones de ambiente siguen abiertas según los artefactos del banco.
