# Device Systems | EV05 · Equipo 2

Diseño y gestión de pruebas de software — SENA.

## Estado definitivo

Cierre al 03/12/2026: 13/13 issues cerrados como completados y Project #8 en Hecho (captura del líder). Sprint Review realizada con valoración favorable sin observaciones; entrega final en Classroom confirmada por el líder. [PR #32](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/32) aprobado por Manuela e integrado en main ([a9d1645](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/a9d16452350b13ec5d04c4b047317486c7d7db92)). No se acredita ejecución de pruebas, respuesta a las preguntas abiertas, acceso efectivo desde la cuenta del instructor ni calificación.

[Presentación final](sprint-review/EV05_Equipo2_Sprint_Review.pptx) · [Acta](sprint-review/Acta_de_Sprint_Review.md) · [Retrospectiva](sprint-review/Retrospectiva_Sprint_1.md).

## Objetivo y alcance

Diseñar pruebas trazables a las historias de usuario de Device Systems, documentar escenarios, datos, casos y scripts, revisar los artefactos entre pares y presentar el diseño al cliente. La entrega corresponde al diseño de pruebas; no implica resultados de ejecución observados.

El equipo 2 trabaja el módulo **Permisos, navegación y estados de interfaz**: seis historias de usuario y 33 criterios de aceptación.

## Product Backlog

| Historia | Título | Módulo de origen (propuesto) | Issue | Responsable | Revisor interno | Revisor externo | Criterios | Páginas |
| --- | --- | --- | --- | --- | --- | --- | ---: | --- |
| [HU-007](01_Acceso_y_sesion/Proceso_Pruebas_HU-007_Presentar_navegacion_segun_permisos) | Presentar navegación según permisos | Acceso y sesión | [#3](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/3) | @JuanEstebanLT | @robledocordoba123-cmyk | @EmmanuelVilla12 | 7 | 14–15 |
| [HU-008](01_Acceso_y_sesion/Proceso_Pruebas_HU-008_Controlar_el_acceso_a_pantallas) | Controlar el acceso a pantallas | Acceso y sesión | [#4](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/4) | @robledocordoba123-cmyk | @diegobermudez098-can | @EmmanuelVilla12 | 6 | 16–17 |
| [HU-025](03_Prestamos_y_experiencia/Proceso_Pruebas_HU-025_Mostrar_el_inicio_segun_el_perfil) | Mostrar el inicio según el perfil | Préstamos y experiencia | [#7](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/7) | @diegobermudez098-can | @JuanEstebanLT | @EmmanuelVilla12 | 5 | 52–53 |
| [HU-026](03_Prestamos_y_experiencia/Proceso_Pruebas_HU-026_Consultar_informacion_del_servicio) | Consultar información del servicio | Préstamos y experiencia | [#5](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/5) | @JuanEstebanLT | @diegobermudez098-can | @jhoncardona-dev | 5 | 54–55 |
| [HU-027](03_Prestamos_y_experiencia/Proceso_Pruebas_HU-027_Conservar_los_filtros_en_la_direccion) | Conservar los filtros en la dirección | Préstamos y experiencia | [#6](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/6) | @robledocordoba123-cmyk | @JuanEstebanLT | @esneiderj159-ai | 5 | 56–57 |
| [HU-029](03_Prestamos_y_experiencia/Proceso_Pruebas_HU-029_Informar_el_estado_de_los_listados) | Informar el estado de los listados | Préstamos y experiencia | [#8](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/8) | @diegobermudez098-can | @robledocordoba123-cmyk | @emanuelcastanoespinoza-creator | 5 | 60–61 |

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

Flujo del Project: Pendiente → Listo → En curso → En revisión → Hecho. El estado adicional Listo distingue tareas preparadas. Campos HU, Modulo, Iteracion y Esfuerzo estimado (h) configurados; 13 issues y 4 vistas (Tablero Scrum, Product Backlog, Sprint 1 y Revisión cruzada) al 28/11/2026. Iteración candidata y estimaciones iniciales, no capacidad acordada. Los PR de HU se integraron tras aprobación de Grupo 1; revisión interna previa.

## Organización documental

| Ruta | Contenido previsto |
| --- | --- |
| [00_Organizacion/](00_Organizacion/) | Ficha, asignaciones, riesgos, tipos, alcance, DoR y DoD |
| [Sprint_1/](Sprint_1/) | Refinamiento, estimaciones, capacidad y backlog |
| [documentacion/](documentacion/) | Referencias y alcance confirmado |
| [plantillas/](plantillas/) | Referencias a plantillas de trabajo |
| [01_Acceso_y_sesion/](01_Acceso_y_sesion/) | Bancos HU-007 y HU-008 |
| [03_Prestamos_y_experiencia/](03_Prestamos_y_experiencia/) | Bancos HU-025, HU-026, HU-027 y HU-029 |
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

## Estructura por módulo

Las seis HU están organizadas por módulo de origen en carpetas `Proceso_Pruebas_HU-NNN_Nombre`. Consultar [registro de migración](00_Organizacion/Plan_de_migracion_HU.md). Se preserva el historial de los PR de autoría. La convención 01/03 corresponde al plan documentado; la ratificación del instructor queda pendiente.



## Cierre de revisiones externas · 02/12/2026

Corte 02/12/2026, 22:21 COT: las seis HU tienen aprobación externa y fueron integradas en main. 33 CA asociados, 20 completos propuestos y 13 parciales; 94 casos, 94 scripts y 138 registros CSV en el corte estructural anterior. No se acredita ejecución, aceptación del producto ni respuesta del PO. Este párrafo corresponde al corte histórico del 02/12. Las seis revisiones al Grupo 3 se completaron el 03/12; issues #21–23 cerrados.

| HU | PR | Revisor externo | SHA aprobado | Merge | Banco integrado |
|---|---|---|---|---|---|
| HU-007 | [#14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14) | @EmmanuelVilla12 | [78c4831](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/78c483179d6b4d581f980f7baff43079dd91d816) | [d086831](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/d08683128ad65aae420f61372f54ba56d8f859eb) | [Carpeta](01_Acceso_y_sesion/Proceso_Pruebas_HU-007_Presentar_navegacion_segun_permisos) |
| HU-008 | [#24](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/24) | @EmmanuelVilla12 | [46df7cd](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/46df7cd2ba85fffc2d59e20dd05896d18e597880) | [ed03d8d](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/ed03d8ddd160d5e395c7e3412cf029a8b36d832e) | [Carpeta](01_Acceso_y_sesion/Proceso_Pruebas_HU-008_Controlar_el_acceso_a_pantallas) |
| HU-025 | [#19](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/19) | @EmmanuelVilla12 | [aa209d9](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/aa209d99b5d4966d8fbe00c357888e155493c026) | [c88986b](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/c88986bba1cb02f9cb0958fe0c8596be27cde105) | [Carpeta](03_Prestamos_y_experiencia/Proceso_Pruebas_HU-025_Mostrar_el_inicio_segun_el_perfil) |
| HU-026 | [#15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/15) | @jhoncardona-dev | [27338da](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/27338dade17cc0198bb60ecd3bfd365cd0bdb61e) | [446f810](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/446f81050decc0a96c2dd446f7a1c9bbdfc48cb9) | [Carpeta](03_Prestamos_y_experiencia/Proceso_Pruebas_HU-026_Consultar_informacion_del_servicio) |
| HU-027 | [#25](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/25) | @esneiderj159-ai | [759feaf](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/759feaf31efe88b52cb5b954810bcc3929cd1360) | [82cf1f2](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/82cf1f2a15f4c552be6740ded8f253d545f18a08) | [Carpeta](03_Prestamos_y_experiencia/Proceso_Pruebas_HU-027_Conservar_los_filtros_en_la_direccion) |
| HU-029 | [#20](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/20) | @emanuelcastanoespinoza-creator | [3c2f8d9](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/3c2f8d958c83a1716aeedf168e4c3121d3d6cdf1) | [5e806b7](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/5e806b71cec7572af15c86a25d81b2c1a9d55347) | [Carpeta](03_Prestamos_y_experiencia/Proceso_Pruebas_HU-029_Informar_el_estado_de_los_listados) |

[Índice de entrega](documentacion/Indice_entrega_EV05.md) · [Matriz general](sprint-review/Matriz_general_de_trazabilidad.md) · [Informe QA](gestion/Informe_QA_EV05.md) · [Sprint Review](sprint-review/README.md). Migración de 316 archivos aprobada en [PR #29](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/29) e integrada en [main](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/df90261335e68d0f18623da065ee2c333203160d). Estado final: 13/13 issues cerrados; el acceso efectivo del instructor sigue sin comprobación independiente.
