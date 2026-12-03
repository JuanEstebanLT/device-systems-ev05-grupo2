# Recorrido guiado · HU-007

**Estado:** propuesta de presentación, sin ejecución.
**Referencia de trabajo:** [PR #14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14), versión documental 0.6 (aprobada externamente por Emmanuel Villa el 02/12; integrada). La HU se elige por el riesgo de acceso excesivo y pérdida de funciones permitidas.

## Cadena de navegación

[Tablero #8](https://github.com/users/JuanEstebanLT/projects/8) → [issue #3](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/3) → [ficha HU-007](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/README.md) → [criterios](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/01_Preparacion/1.2_Criterios_de_aceptacion.md) → [matriz](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.2_Matriz_de_trazabilidad.md) → caso → script → resultado esperado.

Los enlaces de diseño apuntan al commit corregido del PR #14. Actualizar al commit definitivo si hay cambios posteriores; no confundir la versión corregida con una aprobada. La matriz general provisional está en [PR #17](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/17).

## Caso habitual · INT-NAV-002

**CA-HU-007-02 — Navegación de usuario** (ficha original, p. 14):

> Dado que tengo sesión con rol usuario, Cuando consulto el menú, Entonces se muestran las funciones permitidas de cuenta y consulta, incluida la solicitud de préstamo para mí y Mis préstamos, sin acciones de gestión de equipos, panel detallado ni devoluciones.

- Riesgo: acceso excesivo o pérdida de funciones propias.
- [Caso INT-NAV-002](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.4_Casos_de_prueba/INT-NAV-002.md) · [Script SCR-INT-NAV-002](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-NAV-002.md).
- Datos: D-002; cuenta ficticia U01, rol usuario, sesión vigente. No se emplean credenciales reales.
- Condiciones previas: ambiente QA autorizado, versión y rutas registradas, punto de control restaurado y perfil confirmado. Ambiente todavía no confirmado.
- Tipo de prueba: funcional, caja negra, tabla de decisión.

| Paso | Acción o verificación | Resultado esperado observable |
|---:|---|---|
| 1 | Abrir el menú con sesión de usuario. | Menú de usuario visible. |
| 2 | Inspeccionar opciones de cuenta y consulta. | Cuenta, consultas, solicitud propia y Mis préstamos disponibles. |
| 3 | Inspeccionar opciones de gestión. | No se ofrecen gestión de equipos, panel detallado ni devoluciones. |
| 4 | Seleccionar Mis préstamos. | Se abre la función autorizada. |

Postcondición: sesión de usuario permanece vigente. Evidencia futura: captura del menú y pantalla Mis préstamos. Estado: no ejecutado; criterio con diseño completo propuesto, aprobado como diseño; no ejecutado.

## Excepción · INT-NAV-009

**CA-HU-007-06 — Controles no eludibles** (ficha original, p. 15):

> Dado que una función no se muestra porque mi rol no la permite, Cuando abro directamente su dirección, Entonces el control de acceso sigue aplicándose y la ocultación del menú no concede permiso.

- Riesgo: acceso indebido a pantalla protegida.
- [Caso INT-NAV-009](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.4_Casos_de_prueba/INT-NAV-009.md) · [Script SCR-INT-NAV-009](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-NAV-009.md).
- Datos: D-009; cuenta ficticia U01, rol usuario; equipo ficticio E00; dirección real de edición pendiente de confirmar.
- Condiciones previas: ambiente QA autorizado, versión y ruta verificadas, punto de control restaurado, sesión de U01 vigente, E00 registrado y instantánea previa y S01 o A01 para consulta autorizada en sesión separada.
- Tipo de prueba: funcional, caja negra, tabla de decisión.

| Paso | Acción o verificación | Resultado esperado observable |
|---:|---|---|
| 1 | Inspeccionar las acciones disponibles para usuario. | Edición de equipos no se ofrece como autorizada. |
| 2 | Registrar la dirección real (PA-01) y abrir directamente la edición de E00. | Se presenta Acceso denegado (HU-008) y no se carga el formulario de edición. |
| 3 | Verificar la sesión de U01 abriendo Mis préstamos desde el menú. | Mis préstamos se abre sin pedir nuevamente el ingreso. |
| 4 | Consultar E00 con una cuenta de control autorizada. | Registro sin cambios respecto al punto de control. |

Postcondición: E00 intacto y sesión U01 vigente. Evidencia futura: menú, dirección, rechazo y consulta de control. Estado: no ejecutado; cobertura parcial de CA-06 por confirmación de rutas y contrato. La comprobación complementaria de operación protegida se documenta en [INT-NAV-013](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.4_Casos_de_prueba/INT-NAV-013.md). No inventar dirección, respuesta HTTP ni captura.

## Condiciones de calidad

| Condición | Relación con el recorrido | Diseño complementario |
|---|---|---|
| RNF-002 | Comprobación del permiso y conservación de registros ante rechazo. | INT-NAV-009 e INT-NAV-013; parcial. |
| RNF-004 | Controles identificables, alcanzables y activables con teclado. | [INT-NAV-011](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.4_Casos_de_prueba/INT-NAV-011.md). |
| RNF-005 | Acciones permitidas utilizables en computador y móvil. | [INT-NAV-012](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.4_Casos_de_prueba/INT-NAV-012.md). |

Los casos complementarios no se consideran ejecutados durante la exposición. [Datos CSV](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.3_Datos_de_prueba.csv) · [Revisión por pares](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.7_Revision_por_pares.md).

## Cambio real surgido de la revisión

Manuela solicitó en PR #14 la verificación omitida de la regla 28 (ficha p. 15). Se incorporó en v0.4, sin agregar CA. Comparar [script anterior](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/6a1ee3b43efb1c440d8d332beb871edb253b1569/historias-de-usuario/HU-007/02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-NAV-004.md) con [script corregido, paso 4](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-NAV-004.md). [Revisión 2.7](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.7_Revision_por_pares.md) · [PR #14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14) · [Caso INT-NAV-004](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.4_Casos_de_prueba/INT-NAV-004.md) · [Script corregido](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-NAV-004.md). Confirmación interna histórica de v0.5 por Manuela el 30/11. La aprobación externa de v0.6 quedó registrada por Emmanuel Villa el 02/12; no ejecutado.

## Pregunta al cliente

¿Qué consecuencias tendría que una persona con rol usuario pudiera editar un equipo mediante una dirección directa? ¿Qué mensaje necesita recibir para entender que su sesión sigue vigente pero no tiene permiso? Registrar la respuesta real en el [acta](Acta_de_Sprint_Review.md).


**Cambio externo confirmado:** [commit 78c4831](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/78c483179d6b4d581f980f7baff43079dd91d816) registra la dirección usada (PA-01), hace observable el rechazo y explicita que E00 se restaura después de 005 antes de otro caso. Conservar la URL real pendiente de QA y la cobertura parcial de CA-06.
