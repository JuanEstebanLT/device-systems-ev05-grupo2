# Sustentación individual · Juan Esteban Lezcano Tejada · EV05

Material de estudio y práctica oral, no acta de evaluación. Fuentes: fichas HU-007 pp. 14–15 y HU-026 pp. 54–55, artefactos de autoría fijados a SHA, guía EV05 pp. 20–23. Corte 02/12/2026. Actualizar estados antes de sustentar.

## Apertura sugerida (45 segundos)

Mi responsabilidad fue coordinar el repositorio y el tablero, diseñar HU-007 y HU-026, consolidar la matriz general y preparar la Sprint Review. Mis dos PR de autoría son [#14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14) y [#15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/15). Diseñé 23 casos y 23 scripts, con 50 variantes ficticias. De mis 12 CA, 9 tienen recorrido completo propuesto y 3 parcial: 75 % de cobertura completa propuesta y 100 % de asociación documental. No se han ejecutado pruebas. Mi revisión interna de HU-027 está en [PR #25](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/25#pullrequestreview-6118610501), y dejé cambios solicitados en [PR #19](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/19). HU-007 v0.6 tiene aprobación externa de Emmanuel Villa; HU-026 v0.4 aprobada por Jhon Cardona con comentario no bloqueante PA-02. Ambas integradas.

## HU-007 — Presentar navegación según permisos

[Issue #3](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/3) · [PR #14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14) · [Matriz](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.2_Matriz_de_trazabilidad.md) · [Técnicas](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/01_Preparacion/1.3_Tipos_y_tecnicas_de_prueba.md).

El objetivo es que cada perfil tenga las opciones de navegación que le corresponden, sin que ocultar una opción permita eludir autorización. Usé caja negra y tabla de decisión para sesión y rol, partición de equivalencia para perfiles, transición de estados para ingreso/cierre y valores límite 0 frente a 1 préstamo asociado para eliminación (HU-017). Un préstamo devuelto sigue siendo historial: no debe eliminarse el equipo.

| CA | Explicación |
|---|---|
| 01 | Visitante: consulta pública, registro e ingreso. |
| 02 | Usuario: cuenta, consultas, solicitud propia y Mis préstamos; sin funciones de soporte. |
| 03 | Soporte: gestión de equipos y préstamos, panel y devoluciones; no Eliminar dispositivo. |
| 04 | Administrador: funciones de soporte y eliminación confirmada solo sin préstamos asociados. |
| 05 | Con sesión, Registro e Iniciar sesión redirigen a Inicio. |
| 06 | Dirección directa no elude el control de rol. Parcial por rutas y contrato pendientes. |
| 07 | Tras cerrar sesión, menú de visitante y sin acceso autenticado. |

13 casos/scripts, 31 variantes, 6/7 completos propuestos (85,7 %), 1 parcial. RNF-002 autorización, RNF-004 teclado, RNF-005 computador/móvil. Regla 28 es restricción adicional, no octavo CA.

**Ejemplo oral:** en INT-NAV-009, una cuenta U01 intenta abrir la dirección de edición de E00. Espero Acceso denegado, ausencia de formulario y sesión vigente; comparo E00 mediante S01 o A01 en sesión separada con la instantánea previa. No afirmo una respuesta HTTP ni URL específica. [Script](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-NAV-009.md).

**Cambio real:** Manuela identificó la omisión de regla 28. Incorporé su verificación en INT-NAV-004, script, datos y matriz; v0.5 aprobada internamente en PR #14, 30/11. El 02/12 Emmanuel Villa aprobó v0.6 tras concretar el rechazo observable de 009, añadir campo de dirección y restauración de E00. No se ha ejecutado ninguna prueba.

## HU-026 — Consultar información del servicio

[Issue #5](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/5) · [PR #15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/15) · [Matriz](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/27338dade17cc0198bb60ecd3bfd365cd0bdb61e/historias-de-usuario/HU-026/02_Implementacion/2.2_Matriz_de_trazabilidad.md) · [Datos](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/27338dade17cc0198bb60ecd3bfd365cd0bdb61e/historias-de-usuario/HU-026/02_Implementacion/2.3_Datos_de_prueba.md) · [Técnicas](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/27338dade17cc0198bb60ecd3bfd365cd0bdb61e/historias-de-usuario/HU-026/01_Preparacion/1.3_Tipos_y_tecnicas_de_prueba.md).

Diseñé la consulta pública del estado, versión, límites de uso e identificador de respuesta. La interfaz no debe exponer secretos ni inventar estado correcto ante fallo. Usé caja negra, partición de equivalencia (respuesta completa, fallo con respuesta, fallo sin respuesta y campos omitidos), transición de estados del bloque y tabla de decisión para sesión y respuesta. No diseñé pruebas de carga: esta HU informa límites, no prueba el agotamiento de cuotas.

| CA | Explicación |
|---|---|
| 01 | Información pública completa, parcial hasta confirmar mapeo/contrato y respuesta incompleta. |
| 02 | Acceso sin sesión. |
| 03 | No exponer contraseñas ni configuración secreta. |
| 04 | Informar fallo sin simular éxito. |
| 05 | Límites e identificador reales, parcial por contrato/metadatos y respuesta incompleta. |

10 casos/scripts, 19 variantes, 3/5 completos propuestos (60 %), 2 parciales. RNF-001 confidencialidad, RNF-006 límites, RNF-008 trazabilidad de respuesta y RNF-005 adaptación. La consulta es de solo lectura.

**Caso habitual INT-SER-001:** U01 y R-A, respuesta ficticia con disponible, versión 1.2.3-qa, ID QA-RESP-A, tiempo 42 ms de ejemplo. Expandir y comparar los cuatro campos visibles; los metadatos de versión y tiempo se contrastan en respuesta, no se exige visualizar el tiempo. [Script](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/27338dade17cc0198bb60ecd3bfd365cd0bdb61e/historias-de-usuario/HU-026/02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-SER-001.md).

**Caso de excepción INT-SER-004:** respuesta R-E, ID QA-ERR-A, aviso de fallo sin éxito simulado ni marcador interno QA-ERR-DEMO. [Script](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/27338dade17cc0198bb60ecd3bfd365cd0bdb61e/historias-de-usuario/HU-026/02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-SER-004.md). Los datos son ficticios, no respuestas observadas.

**Límites de uso de la ficha:** ingreso 5, registro 3, consulta de usuarios 30 y creación de préstamos 10 solicitudes por minuto. Comparar etiquetas, cantidades y unidades; no saturar el servicio.

**Solo lectura:** INT-SER-009 compara instantáneas autorizadas del punto P0 (U01, EQ01, PR01) antes y después de expandir el bloque. [Script](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/27338dade17cc0198bb60ecd3bfd365cd0bdb61e/historias-de-usuario/HU-026/02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-SER-009.md).

## Preguntas de práctica y respuestas breves

| Pregunta probable | Respuesta sugerida |
|---|---|
| ¿Qué entregaron? | Diseño trazable, no ejecución; análisis, escenarios, casos, datos, scripts, matrices y revisiones. |
| ¿Caso y script son iguales? | No. El caso establece objetivo, contexto, datos y resultado esperado; el script describe pasos y verificaciones reproducibles. |
| ¿Qué es un oráculo? | Referencia para distinguir comportamiento correcto de incorrecto, por ejemplo E00 intacto frente a su instantánea previa. |
| ¿Por qué caja negra? | Evalúo entradas, condiciones y salidas observables sin asumir código fuente. |
| ¿Por qué tabla de decisión en HU-007? | Permisos dependen de sesión y rol; la tabla muestra combinaciones y acciones autorizadas. |
| ¿Por qué probar 0 y 1 préstamo? | El límite de elegibilidad es ausencia total de préstamos; un préstamo incluso devuelto impide eliminación. |
| ¿Ocultar menú garantiza seguridad? | No. Deben mantenerse controles de acceso a direcciones y operaciones del servicio. |
| ¿HU-026 exige iniciar sesión? | No: el bloque es público; CA-02 permite acceso visitante. |
| ¿Cómo pruebas que no se revelan secretos? | Uso marcadores ficticios y compruebo que no aparecen en la respuesta pública ni en la interfaz. |
| ¿Se debe mostrar el tiempo de atención? | Se contrasta en la respuesta según RNF-008; no se impone como campo visible de HU-026. |
| ¿Por qué tienes CA parciales? | HU-007 CA-06 requiere rutas/contrato; HU-026 CA-01/05 dependen de campos, metadatos y manejo de respuesta incompleta. |
| ¿Cobertura del equipo? | 20 de 33 completos propuestos (60,61 %), 13 parciales, todos asociados; 94 casos/scripts, cero ejecuciones. |
| ¿Qué hiciste como revisor? | En #25 detecté que INT-FIL-012 solo comparaba contadores/disponibilidad; se añadió comparación de cuentas, equipos y préstamos con atributos y tres variantes. La aprobación interna del ajuste está registrada; PA-06 queda abierta. |
| ¿Qué diferencia DoR y DoD? | DoR: condiciones para seleccionar una HU. DoD: condiciones de salida del diseño, trazabilidad, scripts repetibles, revisión externa resuelta e integración. |
| ¿Por qué no se fusionan las HU todavía? | La guía requiere aprobación del Grupo 1; aprobación interna no basta. |
| ¿Sprint Review y retrospectiva? | Review: contrastar el diseño con el cliente y acordar ajustes. Retrospectiva: mejorar el proceso del equipo, con responsable y momento de verificación. |

## Cierre personal

Mostrar las PR, la revisión realizada y un enlace completo de CA a resultado esperado. No memorizar respuestas como si fueran resultados ejecutados; explicar riesgo, dato, acción y oráculo. Si el instructor pregunta por una PA, indicar que está pendiente y qué artefactos cambiarían al resolverla.


**Corte final:** HU-026 PA-02 no bloqueante: precisar SCR-INT-SER-010 tras respuesta del PO; CA-01 y CA-05 siguen parciales. [PR #15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/15).
