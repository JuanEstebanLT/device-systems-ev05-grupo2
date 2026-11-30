# SCR-INT-ACC-008 · Apertura de Mis préstamos con rol de usuario

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-ACC-008.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-ACC-008 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que una persona usuaria con sesión abre Mis préstamos y ve solo sus préstamos. |
| Caso asociado | INT-ACC-008 · CA-HU-008-04 |
| Antes de empezar | Punto de control PC-008 restaurado. Sesión vigente de U01. |
| Variantes | D-008. Repetir el script completo por cada variante, desde PC-008. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Con la sesión de U01, abrir el menú. | El menú muestra Mis préstamos. |
| 2 | Paso | Seleccionar Mis préstamos. | La aplicación abre la pantalla. |
| 3 | Verificación | Observar la pantalla. | Se abre Mis préstamos; no hay Acceso denegado. |
| 4 | Verificación | Revisar los préstamos listados. | Solo aparece P01 (equipo E01). |

**Estado final esperado:** Sesión de U01 vigente. Ningún registro cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
