# SCR-INT-ACC-004 · Retorno al Panel de préstamos después de iniciar sesión con rol de soporte o administrador

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-ACC-004.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-ACC-004 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que, si se pidió el Panel de préstamos sin sesión e inicia sesión soporte o administrador, se abre el panel. |
| Caso asociado | INT-ACC-004 · CA-HU-008-02 |
| Antes de empezar | Punto de control PC-008 restaurado. Navegador sin sesión. Cuentas S01 y A01 activas. Cada variante se ejecuta en una ventana privada nueva. |
| Variantes | D-004A, D-004B. Repetir el script completo por cada variante, desde PC-008. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Sin sesión, escribir la dirección del Panel de préstamos y presionar Enter. | Se muestra la solicitud de inicio de sesión. |
| 2 | Paso | Diligenciar el correo y la contraseña de la cuenta de la variante (S01 o A01). | Los campos quedan diligenciados. |
| 3 | Paso | Seleccionar Iniciar sesión. | Se inicia la sesión. |
| 4 | Verificación | Observar qué pantalla se abre. | Se abre el Panel de préstamos, no el Inicio. |
| 5 | Verificación | Buscar el préstamo P01 en el panel. | P01 aparece con su usuario (U01) y su equipo (E01). |

**Estado final esperado:** Sesión de la cuenta usada vigente. Ningún registro cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
