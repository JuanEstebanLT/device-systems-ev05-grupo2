# SCR-INT-ACC-011 · Acceso denegado después de iniciar sesión con un rol sin permiso para el destino

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-ACC-011.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-ACC-011 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que si se pidió una pantalla de soporte sin sesión y luego ingresa una persona usuaria, no se abre y se informa Acceso denegado. |
| Caso asociado | INT-ACC-011 · CA-HU-008-06; regla 27 |
| Antes de empezar | Punto de control PC-008 restaurado. Navegador sin sesión. Cuenta U01 activa. Cada variante en una ventana privada nueva. |
| Variantes | D-011A, D-011B. Repetir el script completo por cada variante, desde PC-008. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Sin sesión, escribir la dirección de la pantalla de la variante y presionar Enter. | Se muestra la solicitud de inicio de sesión. |
| 2 | Paso | Diligenciar el correo y la contraseña de U01. | Los campos quedan diligenciados. |
| 3 | Paso | Seleccionar Iniciar sesión. | Se inicia la sesión de U01. |
| 4 | Verificación | Observar qué se presenta. | Acceso denegado; la pantalla pedida no se abre. |
| 5 | Paso | Abrir Mis préstamos desde el menú. | Se abre sin pedir un nuevo ingreso. |
| 6 | Verificación | Confirmar la sesión. | La sesión de U01 sigue vigente. |

**Estado final esperado:** Sesión de U01 vigente. E00 y P01 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
