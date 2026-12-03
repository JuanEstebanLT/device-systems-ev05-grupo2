# Plan de liderazgo y seguimiento · EV05 · Equipo 2

**Corte:** 28/11/2026 (Colombia). **Estado:** propuesta de gestión para validación del equipo.

## Sprint Goal propuesto

Entregar el diseño trazable de pruebas de las seis historias de permisos, navegación y estados de interfaz, con cobertura por criterio, casos y scripts reproducibles, revisión independiente y una Sprint Review que permita al cliente aclarar riesgos y acuerdos. No corresponde a ejecución del producto.

## Distribución

| Responsable | Diseño | Revisión | Gestión |
|---|---|---|---|
| Juan Esteban Lezcano Tejada | HU-007 (#3), HU-026 (#5) | HU-025 (#7), HU-027 (#6) | #1, #11, #12; coordinación |
| Manuela Córdoba Robledo | HU-008 (#4), HU-027 (#6) | HU-007 (#3), HU-029 (#8), configuración #1 | #10 control transversal |
| Diego Bermúdez | HU-025 (#7), HU-029 (#8) | HU-008 (#4), HU-026 (#5) | Aportar a revisión y Sprint Review |

Asignaciones de HU confirmadas en GitHub; reparto de exposición pendiente de confirmar conjuntamente.

## Riesgos e impedimentos

| ID | Riesgo / impedimento | Impacto | Tratamiento | Responsable previsto | Estado |
|---|---|---|---|---|---|
| R-01 | Dos bancos aún no publicados en el corte | Matriz y entrega incompletas | Entrega independiente y PR por HU; verificar trazabilidad | Manuela y Diego | Abierto |
| R-02 | CA-HU-007-06 parcial; contrato y rutas no confirmados | Acceso indebido no suficientemente especificado | Aclarar PA-01/02 y coordinar HU-008 | Juan Esteban; PO/ambiente | Abierto |
| R-03 | CA-HU-026-01 y 05 parciales | Información de servicio inconsistente | Confirmar mapeo, unidades y política de respuestas incompletas | Juan Esteban; PO/ambiente | Abierto |
| R-04 | Revisiones independientes pendientes | No se puede aceptar diseño definitivo | Resolver observaciones en PR y 2.7 | Revisores asignados | Abierto |
| R-05 | Ambientes, versión y datos de QA sin confirmar | No se acredita ejecución | Mantener diseño sin ejecución; solicitar información si se requiere | Equipo y responsable del ambiente | Abierto |
| R-06 | Guía EV05 contrastada directamente | Requisitos adicionales identificados | Adecuar organización, Sprint, tablero y revisión cruzada | Líder | Fuente confirmada; adecuación en curso |
| R-07 | Fechas reportadas en PR #16, pendientes de cotejar Classroom | Riesgo de coordinación | Confirmar con instructor y registrar fechas reales | Líder | Abierto |

## Flujo de cierre

1. Completar y publicar cada banco en su rama; vincular el issue, matriz, caso y script.
2. Revisar internamente y solicitar revisión externa del Grupo 1; registrar cambios; no aprobar el propio trabajo. Resolver vacíos o registrarlos explícitamente con el PO.
3. Integrar PR de HU aprobados por Grupo 1 en main; verificar cierre y estado Done; eliminar únicamente ramas integradas.
4. Consolidar #10 y #11 con las seis HU y 33 CA; verificar riesgos, cifras, enlaces y condiciones de calidad.
5. Confirmar recorrido, ensayar 15 minutos (contrastar 20 min reportados), registrar acuerdos reales en #12; actualizar artefactos y backlog según decisiones.
6. Verificar main, README, issues, milestones y tablero antes de entregar. Mantener fuentes originales privadas salvo autorización.

[Tablero](https://github.com/users/JuanEstebanLT/projects/8) · [PR #14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14) · [PR #15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/15) · [PR #16](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/16) · [PR #17](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/17) · [PR #18](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/18).

## Revisión cruzada y planificación

| HU del Grupo 3 | Revisor propuesto Grupo 2 | Estado |
|---|---|---|
| HU-010, HU-011 | @JuanEstebanLT | Aprobado 03/12/2026 (PR #7 y #11) |
| HU-012, HU-013 | @robledocordoba123-cmyk | Aprobado 03/12/2026 (PR #12 y #10) |
| HU-022, HU-024 | @diegobermudez098-can | Aprobado 03/12/2026 (PR #8 y #9) |

El Grupo 1 revisa nuestras seis HU y designa personas; el Grupo 2 revisa todas las HU de Grupo 3. [Capacidad](../Sprint_1/Capacidad_QA.md) y [Sprint Backlog](../Sprint_1/Sprint_Backlog_QA.md) pendientes de acuerdo real. [Mapa de riesgos](../00_Organizacion/Mapa_de_riesgos.md) prevalece para el seguimiento actualizado.


## Actualización de seguimiento · 28/11/2026

Project #8 configurado con 22 campos, 13 issues, 4 vistas y estados en español; evidencia de configuración compartida por el líder. Revisiones salientes registradas en #21, #22 y #23, pendientes de acceso a Grupo 3. [Plan de migración](../00_Organizacion/Plan_de_migracion_HU.md) define rutas objetivo propuestas; no se ha movido ningún banco. PR #18 actualizado con guion v0.2 y retrospectiva preparada; sesión, ensayo y acuerdos reales pendientes. No cerrar #1 hasta confirmar accesos, estructura y aprobación.
