# SCR-INT-ACC-003 · Retorno a Mis préstamos después de iniciar sesión como usuario

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-ACC-003.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-ACC-003 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que, si se pidió Mis préstamos sin sesión e inicia sesión una cuenta con permiso, se abre Mis préstamos. |
| Caso asociado | INT-ACC-003 · CA-HU-008-02 |
| Antes de empezar | Punto de control PC-008 restaurado. Navegador sin sesión. Cuenta U01 activa con el préstamo P01 (equipo E01). |
| Variantes | D-003. Repetir el script completo por cada variante, desde PC-008. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Sin sesión, escribir la dirección de Mis préstamos y presionar Enter. | Se muestra la solicitud de inicio de sesión. |
| 2 | Paso | Diligenciar el correo y la contraseña de U01. | Los campos quedan diligenciados. |
| 3 | Paso | Seleccionar Iniciar sesión. | Se inicia la sesión de U01. |
| 4 | Verificación | Observar qué pantalla se abre. | Se abre Mis préstamos, no el Inicio. |
| 5 | Verificación | Revisar los préstamos listados. | Solo aparece P01 (equipo E01) de U01. |

**Estado final esperado:** Sesión de U01 vigente. Ningún registro cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
