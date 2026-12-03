# Presentación de Sprint Review · EV05 · Grupo 2

Distribución de la presentación final de 14 diapositivas utilizada el 03/12/2026, según notas del PPTX. Tiempos planificados; no son medición de duración real.

| N.º | Tema | Responsable | Tiempo previsto |
|---:|---|---|---|
| 1 | Presentación de Device Systems | Juan Esteban | 00:00–00:35 |
| 2 | Seis HU, un diseño trazable | Juan Esteban | 00:35–02:00 |
| 3 | HU-007: navegación según permisos | Juan Esteban | 02:00–03:00 |
| 4 | HU-026: información del servicio | Juan Esteban | 03:00–04:00 |
| 5 | Del tablero al resultado esperado | Manuela | 04:00–04:40 |
| 6 | Caso habitual INT-NAV-002 | Manuela | 04:40–05:35 |
| 7 | Script del caso habitual | Manuela | 05:35–07:00 |
| 8 | Caso de excepción INT-NAV-009 | Diego | 07:00–07:55 |
| 9 | Script del caso de excepción | Diego | 07:55–09:20 |
| 10 | Condiciones de calidad y RNF | Diego | 09:20–10:00 |
| 11 | Evidencia real de revisión por pares | Manuela | 10:00–12:00 |
| 12 | Diálogo con el cliente | Equipo | 12:00–15:00 |
| 13 | Conclusiones y próximos pasos | Juan Esteban | 15:00–17:00 |
| 14 | Referencias y participación individual | Anexo | Consulta |
| — | Demostración de GitHub | Equipo | 17:00–20:00 |

## Guion de apoyo (preparación histórica)

### Juan Esteban · diapositivas 1–2 · 00–02

Presentamos el diseño de pruebas del módulo Permisos, navegación y estados de interfaz. Seis historias aprobadas externamente e integradas, 33 criterios asociados, 20 con cobertura completa propuesta y 13 parciales. Son 94 casos, 94 scripts y 138 registros de datos ficticios. El PR #29 integró los 316 archivos migrados; el tablero registra doce issues cerrados de trece al momento de la sustentación. Esto demuestra diseño documentado, no ejecución.

### Juan Esteban · diapositivas 3–4 · 02–04

HU-007: 7 CA, 6 completos propuestos y 1 parcial; 13 casos/scripts y 31 datos ficticios; PR #14. HU-026: 5 CA, 3 completos propuestos y 2 parciales; 10 casos/scripts y 19 datos ficticios; PR #15. Consultar las notas del PPTX definitivo.

### Manuela · diapositivas 5–7 · 04–07

Abrir [issue #3](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/3), ficha, matriz, caso y script del CA-HU-007-02. El dato D-002 utiliza U01, rol usuario y sesión vigente; el ambiente QA debe confirmarse. Abrir el menú, inspeccionar cuenta y consultas, comprobar ausencia de gestión de equipos, panel detallado y devoluciones; seleccionar Mis préstamos. Se espera que se abra la función autorizada y se conserve la sesión. Técnica: tabla de decisión, caja negra funcional.

### Diego · diapositivas 8–10 · 07–10

CA-HU-007-06: el control de acceso debe mantenerse por dirección directa. D-009 usa U01, E00, instantánea previa y S01 o A01 en sesión separada. Verificar que edición no se ofrece; registrar la dirección real de prueba (pendiente); esperar Acceso denegado y ausencia del formulario. Verificar que Mis préstamos sigue disponible y que E00 permanece intacto mediante consulta autorizada. RNF-002 autorización, RNF-004 teclado y RNF-005 adaptación. CA-06 parcial por rutas y contrato pendientes; no inventar URL ni resultados.

### Manuela · diapositiva 11 · 10–12

En [PR #14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14), Emmanuel Villa verificó el cambio de SCR-INT-NAV-009: el resultado pasó de «Se aplica control de rol» a rechazo observable con formulario ausente, registro de dirección y restauración de E00 tras el caso 005. Mostrar [commit 78c4831](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/78c483179d6b4d581f980f7baff43079dd91d816). La regla 28 revisada internamente queda como respaldo.

### Equipo · diapositiva 12 · 12–15

Preguntar qué situación frecuente falta, qué consecuencias tendría un acceso indebido y qué mensaje necesita el usuario. Diego registra las respuestas reales en el acta; distinguir aclaraciones, nuevas solicitudes y dudas.

### Juan Esteban · diapositiva 13 · 15–17

Confirmar únicamente acuerdos registrados durante la sesión: HU/CA, observación, decisión, responsable y fecha. Actualizar backlog y diseño afectados según acuerdos. La retrospectiva será un evento interno separado. Informar que la revisión al Grupo 3 se completó el 03/12/2026: seis PR aprobados.

### Diapositiva 14 · consulta

Referencias: GA-220501096-05, EV05 pp. 19–22; Sprint Review Cliente: Diseño de Pruebas; Historias de Usuario Device Systems pp. 14–15; [índice de entrega y autorías](../documentacion/Indice_entrega_EV05.md).

## Enlaces de apoyo

[Project #8](https://github.com/users/JuanEstebanLT/projects/8) · [Guion completo en Markdown](Guion_Sprint_Review.md) · [Recorrido](Recorrido_de_casos.md) · [Matriz general](Matriz_general_de_trazabilidad.md) · [Acta](Acta_de_Sprint_Review.md) · [Retrospectiva](Retrospectiva_Sprint_1.md).

## Cierre

Cierre al 03/12/2026: 13/13 issues cerrados como completados y Project #8 en Hecho (captura del líder). Sprint Review realizada con valoración favorable sin observaciones; entrega final en Classroom confirmada por el líder. [PR #32](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/32) aprobado por Manuela e integrado en main ([a9d1645](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/a9d16452350b13ec5d04c4b047317486c7d7db92)). No se acredita ejecución de pruebas, respuesta a las preguntas abiertas, acceso efectivo desde la cuenta del instructor ni calificación.

[PowerPoint definitivo](EV05_Equipo2_Sprint_Review.pptx) · [Guion Word histórico](EV05_Equipo2_Guion_Sprint_Review.docx).
