# Device Systems | EV05 · Equipo 2

Diseño y gestión de pruebas de software — SENA.

## Objetivo y alcance

Diseñar pruebas trazables a las historias de usuario de Device Systems, documentar escenarios, datos, casos y scripts, revisar los artefactos entre pares y presentar el diseño al cliente. La entrega corresponde al diseño de pruebas; no implica resultados de ejecución observados.

El equipo 2 trabaja el módulo **Permisos, navegación y estados de interfaz**: seis historias de usuario y 33 criterios de aceptación.

## Product Backlog

| Historia | Título | Módulo de origen (propuesto) | Issue | Responsable | Revisor interno | Revisor externo | Criterios | Páginas |
| --- | --- | --- | --- | --- | --- | --- | ---: | --- |
| [HU-007](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007) | Presentar navegación según permisos | Acceso y sesión | [#3](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/3) | @JuanEstebanLT | @robledocordoba123-cmyk | @EmmanuelVilla12 | 7 | 14–15 |
| [HU-008](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/46df7cd2ba85fffc2d59e20dd05896d18e597880/historias-de-usuario/HU-008) | Controlar el acceso a pantallas | Acceso y sesión | [#4](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/4) | @robledocordoba123-cmyk | @diegobermudez098-can | @EmmanuelVilla12 | 6 | 16–17 |
| [HU-025](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/52c88ae22238881009da451299be623fea419bdf/historias-de-usuario/HU-025) | Mostrar el inicio según el perfil | Préstamos y experiencia | [#7](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/7) | @diegobermudez098-can | @JuanEstebanLT | @EmmanuelVilla12 | 5 | 52–53 |
| [HU-026](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/27338dade17cc0198bb60ecd3bfd365cd0bdb61e/historias-de-usuario/HU-026) | Consultar información del servicio | Préstamos y experiencia | [#5](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/5) | @JuanEstebanLT | @diegobermudez098-can | Grupo 1: por confirmar | 5 | 54–55 |
| [HU-027](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/759feaf31efe88b52cb5b954810bcc3929cd1360/historias-de-usuario/HU-027) | Conservar los filtros en la dirección | Préstamos y experiencia | [#6](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/6) | @robledocordoba123-cmyk | @JuanEstebanLT | Grupo 1: por confirmar | 5 | 56–57 |
| [HU-029](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/c95725be5452060bf6f4ee37bf3ccb7265ddc2f6/historias-de-usuario/HU-029) | Informar el estado de los listados | Préstamos y experiencia | [#8](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/8) | @diegobermudez098-can | @robledocordoba123-cmyk | @emanuelcastanoespinoza-creator | 5 | 60–61 |

Alcance confirmado directamente en GA-220501096-05, EV05 pp. 17–23, documento adjuntado el 28/11/2026. El grupo autor es el 2; el Grupo 1 revisa todas nuestras HU y el Grupo 2 revisa las seis del Grupo 3. Los revisores internos son control previo, no reemplazan al revisor externo designado. Entrega trasladada al 03/12/2026 según confirmación del líder el 02/12; hora límite y horario de Review sujetos a Classroom. La guía no fija estas fechas.

## Equipo

| Integrante | GitHub | Responsabilidad |
| --- | --- | --- |
| Juan Esteban Lezcano Tejada | [JuanEstebanLT](https://github.com/JuanEstebanLT) | Liderazgo, coordinación y QA |
| Manuela Córdoba Robledo | [robledocordoba123-cmyk](https://github.com/robledocordoba123-cmyk) | Diseño y revisión por pares |
| Diego Bermúdez | [diegobermudez098-can](https://github.com/diegobermudez098-can) | Diseño y revisión por pares |

## Gestión del trabajo

- [Dashboard Scrum — Proyecto #8](https://github.com/users/JuanEstebanLT/projects/8)
- [Product Backlog (issues)](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues)
- [Milestones](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/milestones)
- [Guía de contribución](CONTRIBUTING.md)

Flujo del Project: Pendiente → Listo → En curso → En revisión → Hecho. El estado adicional Listo distingue tareas preparadas. Campos HU, Modulo, Iteracion y Esfuerzo estimado (h) configurados; 13 issues y 4 vistas (Tablero Scrum, Product Backlog, Sprint 1 y Revisión cruzada) al 28/11/2026. Iteración candidata y estimaciones iniciales, no capacidad acordada. Los PR de HU solo se integran tras aprobación de Grupo 1; revisión interna previa.

## Organización documental

| Ruta | Contenido previsto |
| --- | --- |
| [00_Organizacion/](00_Organizacion/) | Ficha, asignaciones, riesgos, tipos, alcance, DoR y DoD |
| [Sprint_1/](Sprint_1/) | Refinamiento, estimaciones, capacidad y backlog |
| [documentacion/](documentacion/) | Referencias y alcance confirmado |
| [plantillas/](plantillas/) | Referencias a plantillas de trabajo |
| [historias-de-usuario/](historias-de-usuario/) | Artefactos por HU |
| [gestion/](gestion/) | Acuerdos, seguimiento y calidad |
| [sprint-review/](sprint-review/) | Cobertura, recorrido y acuerdos con el cliente |

Cada HU seguirá las fases de preparación, implementación, ejecución y evaluación de la plantilla del instructor. En esta evidencia se diseñan las pruebas; las fases de ejecución y evaluación no deben contener resultados inventados.

## Definition of Done del diseño

Consultar [DoD](00_Organizacion/DoD.md) y [DoR](00_Organizacion/DoR.md).

- Historia y criterios originales identificados.
- Riesgos, escenarios, casos, datos ficticios y scripts verificables.
- Matriz con cobertura por criterio y condiciones de calidad aplicables.
- Revisión externa del Grupo 1 documentada y observaciones resueltas.
- Enlaces desde el issue a los artefactos y PR aprobado.

## Referencias de trabajo

- GA-220501096-05, sección EV05 (pp. 17–23), Tema 6 y Tema 7.
- Historias de Usuario Device Systems (documentación del instructor).
- Plantilla Proceso Pruebas HU-XXX.
- Ejemplo Proceso Pruebas HU-001.
- Sprint Review Cliente: Diseño de Pruebas.

No publicar materiales originales del instructor sin autorización ni datos o credenciales reales.

## Transición de estructura

Conservar las rutas actuales mientras hay PR de HU abiertos. Plan de migración: carpetas de origen según guía, con `Proceso_Pruebas_HU-NNN_Nombre`, tras coordinar las ramas y validar los enlaces. No duplicar bancos ni moverlos unilateralmente. Ver [matriz](00_Organizacion/Matriz_asignacion_HU.md) y [plan de migración](00_Organizacion/Plan_de_migracion_HU.md).


## Seguimiento documental · 02/12/2026

| HU | PR | Banco vigente al corte | Revisor externo registrado | Estado |
|---|---|---|---|---|
| HU-007 | [#14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14) | [78c4831](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007) | @EmmanuelVilla12 | Aprobada externamente (v0.6); merge pendiente |
| HU-008 | [#24](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/24) | [46df7cd](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/46df7cd2ba85fffc2d59e20dd05896d18e597880/historias-de-usuario/HU-008) | @EmmanuelVilla12 | Aprobada externamente (v0.4); merge pendiente |
| HU-025 | [#19](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/19) | [52c88ae](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/52c88ae22238881009da451299be623fea419bdf/historias-de-usuario/HU-025) | @EmmanuelVilla12 | Cambios externos solicitados; Diego corrige |
| HU-026 | [#15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/15) | [27338da](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/27338dade17cc0198bb60ecd3bfd365cd0bdb61e/historias-de-usuario/HU-026) | Grupo 1: por confirmar | Aprobada internamente v0.4; revisión externa pendiente |
| HU-027 | [#25](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/25) | [759feaf](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/759feaf31efe88b52cb5b954810bcc3929cd1360/historias-de-usuario/HU-027) | Grupo 1: por confirmar | Aprobada internamente v0.2; revisión externa pendiente |
| HU-029 | [#20](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/20) | [c95725b](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/c95725be5452060bf6f4ee37bf3ccb7265ddc2f6/historias-de-usuario/HU-029) | @emanuelcastanoespinoza-creator | Cambios externos solicitados; Diego corrige |

Consultar el [índice de entrega](documentacion/Indice_entrega_EV05.md), [matriz general](sprint-review/Matriz_general_de_trazabilidad.md), [resumen de cobertura](sprint-review/Resumen_de_cobertura.md), [seguimiento](00_Organizacion/Seguimiento_EV05.md) e [informe transversal de calidad](gestion/Informe_QA_EV05.md). 33 criterios asociados, 20 completos propuestos, 13 parciales, 94 casos y 94 scripts, 138 registros de datos; cero corridas acreditadas. PR #16, #17, #18, #26 y #27 integrados; bancos individuales en sus PR. Tras integrar cada HU, actualizar el enlace al directorio definitivo en main y migrar por módulo según plan. Grupo 3: sin solicitudes/enlaces recibidos según líder; mantener #21–23 pendientes y comunicar impedimento al instructor si persiste. No exoneración ni revisión ficticia.
