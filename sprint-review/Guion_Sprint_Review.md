# Guion de Sprint Review · EV05 · Equipo 2

**Versión:** 0.5 · 02/12/2026 · Propuesta para ensayo y revisión del equipo.
**Duración base:** 15 minutos, según PDF del instructor (p. 2: 2 + 6 + 5 + 2). Manuela reportó 20 minutos por equipo en Classroom y entrega de Review el 03/12/2026 a las 14:30 (PR #16 y #18); falta cotejo directo. Extensión opcional solo si se confirma.
**Alcance:** diseño de pruebas; no demostración de ejecución ni aprobación del producto.

| Tiempo | Intervención | Responsable propuesto | Material |
|---|---|---|---|
| 00–02 | Apertura y cobertura | Juan Esteban | [Tablero](https://github.com/users/JuanEstebanLT/projects/8), [PR #17](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/17) |
| 02–05 | Caso habitual INT-NAV-002 | Manuela | [Recorrido](Recorrido_de_casos.md) |
| 05–08 | Excepción INT-NAV-009 | Diego | [Recorrido](Recorrido_de_casos.md) |
| 08–10 | Revisión y cambio documental | Manuela | [Revisión 2.7](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.7_Revision_por_pares.md); [PR #14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14); [Caso INT-NAV-004](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.4_Casos_de_prueba/INT-NAV-004.md); [Script corregido](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-NAV-004.md) |
| 10–13 | Diálogo con el cliente | Equipo; Diego registra | [Acta](Acta_de_Sprint_Review.md) |
| 13–15 | Confirmación de acuerdos y cierre | Juan Esteban; Diego registra | [Acta](Acta_de_Sprint_Review.md) |

## Apertura · 2 minutos

**Juan Esteban:** Buenas tardes. Somos el equipo 2, Permisos, navegación y estados de interfaz de Device Systems. Nuestro alcance asignado comprende HU-007, HU-008, HU-025, HU-026, HU-027 y HU-029, con 33 criterios de aceptación. Hoy revisaremos si nuestros escenarios representan las necesidades de la operación. Presentamos diseño de pruebas, no resultados de ejecución.

Abrir el tablero (Tablero Scrum, Product Backlog, Sprint 1 y Revisión cruzada) y el resumen de cobertura. Al corte 02/12/2026, la matriz v0.5 registra 20/33 completos propuestos (60,61 %) y 13/33 parciales (39,39 %), con 33/33 asociados, 94 casos, 94 scripts, 138 registros CSV y cero corridas. HU-007 v0.6 y HU-008 v0.4 tienen aprobación externa de Emmanuel Villa; HU-025 y HU-029 están en ajuste externo, HU-026 y HU-027 esperan revisión. Ningún banco integrado al corte. Actualizar el estado al cierre, sin confundir diseño con ejecución. [Resumen vigente](Resumen_de_cobertura.md) · [Matriz general vigente](Matriz_general_de_trazabilidad.md) · [PR #17](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/17).

Elegimos HU-007 por el impacto de los permisos: la navegación facilita acceso legítimo pero no sustituye autorización.

## Recorrido guiado · 6 minutos

**Manuela (3 min):** Abrimos #3 desde el tablero, ficha, CA-HU-007-02, matriz, INT-NAV-002, D-002 y SCR-INT-NAV-002. Con cuenta ficticia U01 y sesión de usuario, recorremos cuatro pasos: abrir menú, inspeccionar cuenta y consulta (incluida solicitud propia y Mis préstamos), verificar ausencia de gestión de equipos, panel detallado y devoluciones, y abrir Mis préstamos. La sesión debe mantenerse vigente. Mostrar el resultado esperado, no una ejecución simulada.

**Diego (3 min):** Contrastamos CA-HU-007-06, INT-NAV-009, D-009 y SCR-INT-NAV-009. Con U01, E00 registrado, instantánea previa y S01 o A01 en sesión separada, verificamos que edición no se ofrece, registramos Dirección usada (PA-01), abrimos la dirección real de edición y esperamos Acceso denegado sin formulario; verificamos la sesión abriendo Mis préstamos, y consultamos E00 para comprobar que no cambia. Ruta, contrato y ambiente pendientes; CA-06 sigue parcial. Explicar RNF-002 y casos complementarios RNF-004/005 (teclado y adaptación). No inventar URL, HTTP ni resultados.

## Revisión y diálogo · 5 minutos

**Manuela (2 min):** En la revisión interna del PR #14 sobre v0.3 identifiqué que la regla 28 (ficha p. 15) no tenía verificación explícita: las capacidades de gestión de usuarios del servicio no crean nuevas pantallas web de administración. En v0.4 el autor añadió el paso 4 de SCR-INT-NAV-004 y sincronizó caso, criterio, escenario, datos y matriz. Mostrar antes y después. El resultado esperado es que el administrador no disponga de nuevas pantallas web administrativas para listar, crear, editar o eliminar usuarios derivadas del servicio; distinguir consulta autorizada y perfil propio. No aumenta el número de CA. [Revisión 2.7](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.7_Revision_por_pares.md) · [PR #14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14) · [Caso INT-NAV-004](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.4_Casos_de_prueba/INT-NAV-004.md) · [Script corregido](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-NAV-004.md). Manuela confirmó y aprobó internamente v0.5 el 30/11/2026 en PR #14; el registro 2.7 conserva el historial anterior. Revisión externa del Grupo 1 pendiente. Si Grupo 1 aporta un cambio real resuelto antes de la sesión, priorizarlo con evidencias verificables; conservar este ejemplo como respaldo.

**Equipo (3 min):** ¿Qué situación frecuente falta? ¿Qué consecuencia tendría un acceso indebido? ¿Qué necesita entender el usuario ante una dirección protegida sin permiso? Registrar respuesta real y distinguir aclaración de criterio, solicitud nueva y duda pendiente.

## Cierre · 2 minutos

**Juan Esteban:** Leer los acuerdos realmente registrados, confirmando HU/criterio, observación, decisión o duda, responsable y fecha acordada. Indicar cambios a backlog, matriz y artefactos afectados. Agradecer la revisión. Informar que la retrospectiva será un evento interno separado; su mejora concreta debe tener responsable y momento para verificarla. [Retrospectiva](Retrospectiva_Sprint_1.md).

## Extensión opcional · solo si se confirman 20 minutos

Mantener apertura 00–02 y HU-007 02–08; 08–13 Diego explica HU-029 y riesgo de confundir carga, vacío, error y reintento, mostrando [PR #20](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/20) y su [matriz](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/c95725be5452060bf6f4ee37bf3ccb7265ddc2f6/historias-de-usuario/HU-029/02_Implementacion/2.2_Matriz_de_trazabilidad.md). Seleccionar un caso revisado con dato y oráculo verificables. Si no lo hay, limitarse a explicar riesgo y estado pendiente. Revisión y diálogo 13–18; cierre 18–20. No reducir diálogo ni confundir retrospectiva con Review.

## Fuentes y comprobación

- GA-220501096-05, EV05, p. 22, fases 5–6.
- Guía del instructor, *Sprint Review Cliente: Diseño de Pruebas*, pp. 1–2.
- *Historias de Usuario Device Systems*, pp. 14–15.
- [Issue #12](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/12), [lista de verificación](Lista_de_verificacion.md). Reparto y recorrido propuestos, pendientes de acuerdo del equipo.


## Evidencia externa confirmada para el diálogo

El 02/12 Emmanuel Villa verificó y aprobó [PR #14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14): antes, el paso 2 de SCR-INT-NAV-009 decía «Se aplica control de rol»; en v0.6 espera Acceso denegado y formulario ausente, registra la dirección de prueba y explicita restauración de E00 después de 005. Mostrar [commit 78c4831](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/78c483179d6b4d581f980f7baff43079dd91d816) y aprobación en el PR. Elegir este cambio como evidencia principal; la regla 28 queda como antecedente interno. La sesión y los acuerdos aún no se han realizado. Entrega 03/12 según líder, horario de Classroom por confirmar.
