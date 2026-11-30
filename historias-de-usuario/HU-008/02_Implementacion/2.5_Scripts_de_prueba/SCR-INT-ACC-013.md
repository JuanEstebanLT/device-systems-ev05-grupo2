# SCR-INT-ACC-013 · Pantalla restringida informada como Acceso denegado y no como Página no encontrada

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-ACC-013.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-ACC-013 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que una pantalla existente pero restringida muestra Acceso denegado, mientras una dirección que no existe muestra Página no encontrada. |
| Caso asociado | INT-ACC-013 · Regla 26; CA-HU-008-03 |
| Antes de empezar | Punto de control PC-008 restaurado. Sesión vigente de U01. Dirección inexistente de control acordada en 3.1 (PA-01). |
| Variantes | D-013A, D-013B. Repetir el script completo por cada variante, desde PC-008. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Con la sesión de U01, escribir la dirección del Panel de préstamos y presionar Enter. | La aplicación procesa la solicitud. |
| 2 | Verificación | Leer el mensaje. | Dice Acceso denegado, no Página no encontrada. |
| 3 | Paso | Escribir la dirección inexistente de control y presionar Enter. | La aplicación procesa la solicitud. |
| 4 | Verificación | Leer el mensaje. | Dice Página no encontrada. |
| 5 | Verificación | Comparar los dos mensajes. | Son distintos; la pantalla restringida no se informa como inexistente. |

**Estado final esperado:** Sesión de U01 vigente. Ningún registro cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
