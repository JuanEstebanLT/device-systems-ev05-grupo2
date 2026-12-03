# Presentación de Sprint Review · EV05 · Grupo 2

Material de preparación de la exposición. Duración base: 15 minutos (2 + 6 + 5 + 2). La ampliación a 20 minutos requiere confirmación de Classroom. La sesión no se ha realizado.

## Distribución de las 12 diapositivas

| N.º | Tema | Responsable |
|---:|---|---|
| 1 | Presentación de Device Systems | Juan Esteban |
| 2 | Seis HU, un diseño trazable | Juan Esteban |
| 3 | Del tablero al resultado esperado | Manuela |
| 4 | Caso habitual INT-NAV-002 | Manuela |
| 5 | Script del caso habitual | Manuela |
| 6 | Caso de excepción INT-NAV-009 | Diego |
| 7 | Script del caso de excepción | Diego |
| 8 | Condiciones de calidad y RNF | Diego |
| 9 | Evidencia real de revisión por pares | Manuela |
| 10 | Diálogo con el cliente | Todos |
| 11 | Conclusiones y próximos pasos | Juan Esteban |
| 12 | Referencias y participación individual | Anexo de consulta |

## Guion de apoyo

### Juan Esteban · diapositivas 1–2 · 00–02

Presentamos el diseño de pruebas del módulo Permisos, navegación y estados de interfaz. Seis historias aprobadas externamente e integradas, 33 criterios asociados, 20 con cobertura completa propuesta y 13 parciales. Son 94 casos, 94 scripts y 138 registros de datos ficticios. El PR #29 integró los 316 archivos migrados; el tablero registra nueve issues cerrados de trece. Esto demuestra diseño documentado, no ejecución.

### Manuela · diapositivas 3–5 · 02–05

Abrir [issue #3](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/3), ficha, matriz, caso y script del CA-HU-007-02. El dato D-002 utiliza U01, rol usuario y sesión vigente; el ambiente QA debe confirmarse. Abrir el menú, inspeccionar cuenta y consultas, comprobar ausencia de gestión de equipos, panel detallado y devoluciones; seleccionar Mis préstamos. Se espera que se abra la función autorizada y se conserve la sesión. Técnica: tabla de decisión, caja negra funcional.

### Diego · diapositivas 6–8 · 05–08

CA-HU-007-06: el control de acceso debe mantenerse por dirección directa. D-009 usa U01, E00, instantánea previa y S01 o A01 en sesión separada. Verificar que edición no se ofrece; registrar la dirección real de prueba (pendiente); esperar Acceso denegado y ausencia del formulario. Verificar que Mis préstamos sigue disponible y que E00 permanece intacto mediante consulta autorizada. RNF-002 autorización, RNF-004 teclado y RNF-005 adaptación. CA-06 parcial por rutas y contrato pendientes; no inventar URL ni resultados.

### Manuela · diapositiva 9 · 08–10

En [PR #14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14), Emmanuel Villa verificó el cambio de SCR-INT-NAV-009: el resultado pasó de «Se aplica control de rol» a rechazo observable con formulario ausente, registro de dirección y restauración de E00 tras el caso 005. Mostrar [commit 78c4831](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/78c483179d6b4d581f980f7baff43079dd91d816). La regla 28 revisada internamente queda como respaldo.

### Equipo · diapositiva 10 · 10–13

Preguntar qué situación frecuente falta, qué consecuencias tendría un acceso indebido y qué mensaje necesita el usuario. Diego registra las respuestas reales en el acta; distinguir aclaraciones, nuevas solicitudes y dudas.

### Juan Esteban · diapositiva 11 · 13–15

Confirmar únicamente acuerdos registrados durante la sesión: HU/CA, observación, decisión, responsable y fecha. Actualizar backlog y diseño afectados según acuerdos. La retrospectiva será un evento interno separado. Informar que la revisión al Grupo 3 se completó el 03/12/2026: seis PR aprobados.

### Diapositiva 12 · consulta

Referencias: GA-220501096-05, EV05 pp. 19–22; Sprint Review Cliente: Diseño de Pruebas; Historias de Usuario Device Systems pp. 14–15; [índice de entrega y autorías](../documentacion/Indice_entrega_EV05.md).

## Enlaces de apoyo

[Project #8](https://github.com/users/JuanEstebanLT/projects/8) · [Guion completo en Markdown](Guion_Sprint_Review.md) · [Recorrido](Recorrido_de_casos.md) · [Matriz general](Matriz_general_de_trazabilidad.md) · [Acta](Acta_de_Sprint_Review.md) · [Retrospectiva](Retrospectiva_Sprint_1.md).

## Pendiente antes de aprobar el material

- Archivos incorporados: [PowerPoint](EV05_Equipo2_Sprint_Review.pptx) y [Word](EV05_Equipo2_Guion_Sprint_Review.docx). Estructura interna comprobada; verificar apertura y concordancia durante la revisión formal.
- Ensayo real, verificación de permisos del instructor y duración de Classroom.
- Mantener #12 abierto hasta Review, acuerdos y retrospectiva reales.
