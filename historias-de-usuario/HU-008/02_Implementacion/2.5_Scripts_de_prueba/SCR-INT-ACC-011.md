# SCR-INT-ACC-011 · Acceso denegado después de iniciar sesión con un rol sin permiso para el destino

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-ACC-011.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-ACC-011 |
| Descripción | Pasos y puntos de verificación para comprobar que si se pidió una pantalla de soporte sin sesión y luego ingresa una persona usuaria, no se abre y se informa Acceso denegado. |
| Caso asociado | INT-ACC-011 · CA-HU-008-06; regla 27 |
| Antes de empezar | Punto de control PC-008 restaurado. Cuenta U01 activa. Una ventana privada nueva, sin sesión, para la variante. Sesión de la cuenta de control S01 abierta en otra ventana (no privada). |
| Variantes | D-011A, D-011B. Repetir el script completo por cada variante, desde PC-008. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | En la ventana de la cuenta de control S01, abrir el Inventario y anotar de E00 el tipo, el nombre y la disponibilidad. | E00: portátil «QA-E00», disponible. |
| 2 | Paso | Con S01, abrir P01 en el Panel de préstamos y anotar el usuario, el equipo y el estado. | P01: U01, E01, activo. |
| 3 | Paso | En la ventana privada, sin sesión, escribir la dirección de la pantalla de la variante y presionar Enter. | Se muestra la solicitud de inicio de sesión. |
| 4 | Paso | Diligenciar el correo y la contraseña de U01. | Los campos quedan diligenciados. |
| 5 | Paso | Seleccionar Iniciar sesión. | Se inicia la sesión de U01. |
| 6 | Verificación | Observar qué se presenta. | Acceso denegado; la pantalla pedida no se abre. |
| 7 | Paso | En la misma ventana privada, abrir Mis préstamos desde el menú. | Se abre Mis préstamos sin pedir un nuevo ingreso. |
| 8 | Paso | Recargar la página (F5). | La página se vuelve a cargar. |
| 9 | Verificación | Comprobar que la sesión de U01 sigue vigente. | Sigue abierta Mis préstamos, no aparece el formulario de Iniciar sesión ni un aviso para ingresar, y la lista muestra solo P01 (E01, activo), que es de U01. Si la aplicación muestra el nombre de la persona con sesión, es «Usuaria QA Uno»; si no lo muestra, se anota como no comprobado. |
| 10 | Paso | Con S01, volver a abrir el Inventario. | Se muestra el Inventario. |
| 11 | Verificación | Comparar el tipo, el nombre y la disponibilidad de E00 con el paso 1. | Ningún atributo cambió. |
| 12 | Paso | Con S01, volver a abrir P01 en el Panel de préstamos. | Se muestra P01. |
| 13 | Verificación | Comparar el usuario, el equipo y el estado de P01 con el paso 2. | P01 sigue siendo de U01, con E01 y activo. Si algún atributo no se muestra, se anota como no comprobado; no se da por igual solo porque los códigos coinciden. |

**Estado final esperado:** Sesión de U01 vigente. E00 y P01 con los mismos atributos que en PC-008.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
