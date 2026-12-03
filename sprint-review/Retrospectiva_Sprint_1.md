# Retrospectiva · Sprint 1 · Equipo 2

**Estado:** retrospectiva del Sprint 1, elaborada el 03/12/2026 después de la Sprint Review. Se basa en la evidencia del repositorio y del Project. Equipo: Juan Esteban Lezcano (líder), Manuela Córdoba y Diego Bermúdez. El equipo confirma este contenido al aprobar el PR que la integra. Fuente: GA-220501096-05, EV05, p. 22, fase 6.

## 1. Objetivo del Sprint y resultado

| Objetivo | Resultado verificable al 03/12/2026 |
|---|---|
| Diseñar pruebas trazables de las seis HU del Grupo 2 | 6/6 HU aprobadas por el Grupo 1 e integradas en main. 33 CA asociados (20 con cobertura completa propuesta y 13 parciales), 94 casos, 94 scripts y 138 registros de datos ficticios. Cero ejecuciones. |
| Revisar las seis HU del Grupo 3 | 6/6 PR aprobados el 03/12/2026: [#7](https://github.com/marianauribe57-art/System-devices-qa/pull/7) y [#11](https://github.com/marianauribe57-art/System-devices-qa/pull/11) (Juan Esteban), [#10](https://github.com/marianauribe57-art/System-devices-qa/pull/10) y [#12](https://github.com/marianauribe57-art/System-devices-qa/pull/12) (Manuela), [#8](https://github.com/marianauribe57-art/System-devices-qa/pull/8) y [#9](https://github.com/marianauribe57-art/System-devices-qa/pull/9) (Diego). |
| Mostrar la cadena completa en la Sprint Review | Presentada el 03/12/2026: del Project #8 al resultado esperado de HU-007 y un cambio real surgido de la revisión externa (PR #14). |
| Mantener el tablero al día | 12 de 13 issues cerrados; solo sigue abierto el [#12](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/12) (Sprint Review y retrospectiva). |

## 2. Qué funcionó

| Práctica | Evidencia | Por qué ayudó |
|---|---|---|
| La revisión externa mejoró los resultados esperados | [PR #14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14): en SCR-INT-NAV-009, «Se aplica control de rol» pasó a «Acceso denegado y formulario ausente» ([78c4831](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/78c483179d6b4d581f980f7baff43079dd91d816)). [PR #24](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/24): SCR-INT-ACC-011 compara E00 y P01 antes y después con la cuenta de control S01 ([46df7cd](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/46df7cd2ba85fffc2d59e20dd05896d18e597880)). | Otra persona puede decidir si el caso pasa o falla sin preguntarle al autor. |
| Una rama y un PR por HU, con revisor externo designado | PR [#14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14), [#15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/15), [#19](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/19), [#20](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/20), [#24](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/24) y [#25](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/25). | La autoría de cada integrante queda visible y cada HU se revisa por separado. |
| Control interno antes de la revisión externa | Revisiones internas entre integrantes en los PR de autoría (por ejemplo, Manuela en #14 y #20, Diego en #15 y #24, Juan Esteban en #19 y #25). | Se corrigieron datos, CSV y enlaces antes de que llegara el Grupo 1. |
| Migración ordenada por módulo | [PR #29](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/29): 316 archivos movidos a la estructura definitiva sin perder la autoría. | El repositorio quedó con la estructura de la guía y los enlaces funcionando. |

## 3. Qué se puede mejorar

| Problema | Evidencia | Efecto |
|---|---|---|
| La revisión al Grupo 3 se hizo el último día | Los issues #21–23 estuvieron pendientes desde el 28/11; las seis revisiones se publicaron el 03/12. | El Grupo 3 integró cinco PR minutos después de sus aprobaciones y la HU-010 antes de la aprobación formal del Grupo 2. El margen para responder las observaciones fue reducido (por ejemplo, la de contraseñas en HU-012); no se certifica su resolución. |
| Los resultados poco observables los detectó el revisor externo y no el control interno | Ajustes pedidos por el Grupo 1 en PR #14 (SCR-INT-NAV-009) y PR #24 (SCR-INT-ACC-011). | Hubo una ronda más de correcciones antes de la aprobación. |
| El material de la Sprint Review no estaba sincronizado | Comentario de seguimiento en [PR #30](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/30): el guion en Markdown no coincidía con la diapositiva. Se corrigió en [PR #31](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/31), y la presentación tuvo varias versiones el día de la entrega. | Riesgo de contradecirse frente al cliente y trabajo de última hora. |
| El estado de 2.7 no se actualizó después de la aprobación | En HU-025 y HU-029, el registro 2.7 conserva «confirmación pendiente» aunque el Grupo 1 ya aprobó. | El registro no refleja el estado real de la revisión. |
| Faltó confirmar la capacidad y el acceso | La capacidad en horas reales no se cuantificó, y en la DoD sigue sin marcar «Comprobar acceso del instructor». | No se puede demostrar que el compromiso del Sprint se ajustó a la capacidad. |

## 4. Mejora concreta acordada

| ID | Acción | Responsable | Momento de verificación | Evidencia observable |
|---|---|---|---|---|
| MEJ-01 | Antes de pedir la revisión externa de cada HU, un integrante distinto del autor hace el recorrido de escritorio del script de mayor riesgo y responde por escrito: ¿qué se ve en pantalla que indica que el caso pasó o falló? Si la respuesta no es observable, el autor corrige antes de abrir la revisión externa. | Manuela Córdoba coordina; cada autor aplica la corrección | En el siguiente diseño (Tema 6 o la próxima iteración), antes de solicitar la revisión externa de cada HU | Una fila en 2.7 con revisor interno, fecha, script recorrido, hallazgo y corrección, enlazada desde el PR. |

## 5. Acciones de apoyo para el siguiente Sprint Planning

| Acción | Para qué | Cuándo |
|---|---|---|
| Pedir los enlaces del grupo que revisamos desde el primer día y fijar una fecha límite en el issue de revisión. | Evitar que la revisión saliente quede para el final. | Al iniciar el siguiente Sprint. |
| Dejar una sola versión de la presentación y del guion en el repositorio y no cambiarla el día de la entrega, salvo errores. | Que el guion, la presentación y el repositorio digan lo mismo. | Un día antes de la Sprint Review. |
| Actualizar el estado de 2.7 cuando el revisor externo aprueba. | Que el registro coincida con el PR. | En el mismo momento de la aprobación. |
| Registrar las horas reales disponibles y comprobar que el instructor puede abrir el Project. | Cumplir la regla de carga y la entrega. | En el Sprint Planning. |

Responsable de las acciones de apoyo: se confirma en el siguiente Sprint Planning.

[Acta de Sprint Review](Acta_de_Sprint_Review.md) · [Issue #12](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/12) · [Project #8](https://github.com/users/JuanEstebanLT/projects/8)
