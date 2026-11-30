# SCR-INT-ACC-005 · Acceso denegado a una persona usuaria en el Panel de préstamos

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-ACC-005.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-ACC-005 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que con sesión de usuario el Panel de préstamos responde Acceso denegado, sin datos del panel y sin cerrar la sesión. |
| Caso asociado | INT-ACC-005 · CA-HU-008-03; reglas 24, 26 y 27 |
| Antes de empezar | Punto de control PC-008 restaurado. Sesión vigente de U01. |
| Variantes | D-005. Repetir el script completo por cada variante, desde PC-008. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Con la sesión de U01, escribir la dirección del Panel de préstamos y presionar Enter. | La aplicación procesa la solicitud. |
| 2 | Verificación | Leer el mensaje que se presenta. | Dice Acceso denegado; no es la solicitud de inicio de sesión ni Página no encontrada. |
| 3 | Verificación | Buscar préstamos, contadores o nombres en la pantalla. | No aparece ningún dato del panel. |
| 4 | Paso | Abrir Mis préstamos desde el menú. | Mis préstamos se abre sin pedir un nuevo ingreso. |
| 5 | Verificación | Confirmar que la sesión sigue siendo la de U01. | Aparece P01 de U01; la sesión no se cerró. |

**Estado final esperado:** Sesión de U01 vigente. P01 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
