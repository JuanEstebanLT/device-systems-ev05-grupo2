# SCR-INT-ACC-007 · Apertura de Registrar dispositivo con rol de soporte o administrador

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-ACC-007.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-ACC-007 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que soporte y administrador abren Registrar dispositivo desde el menú con su formulario disponible. |
| Caso asociado | INT-ACC-007 · CA-HU-008-04 |
| Antes de empezar | Punto de control PC-008 restaurado. Sesión vigente de S01 o de A01, según la variante. |
| Variantes | D-007A, D-007B. Repetir el script completo por cada variante, desde PC-008. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Con la sesión de la variante, abrir el menú. | El menú muestra las opciones del rol. |
| 2 | Paso | Seleccionar Registrar dispositivo. | La aplicación abre la pantalla. |
| 3 | Verificación | Observar la pantalla. | Se ve el formulario de registro; no hay Acceso denegado. |
| 4 | Paso | Salir de la pantalla sin enviar el formulario. | No se registra ningún equipo. |

**Estado final esperado:** No se envía el formulario; el inventario no cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
