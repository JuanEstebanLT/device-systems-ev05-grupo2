# SCR-INT-ACC-009 · Dirección directa a pantallas protegidas sin el acceso necesario

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-ACC-009.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-ACC-009 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que al escribir la dirección de una pantalla protegida se aplican las mismas comprobaciones de sesión y rol. |
| Caso asociado | INT-ACC-009 · CA-HU-008-05 |
| Antes de empezar | Punto de control PC-008 restaurado. Para D-009A sin sesión; para D-009B y D-009C sesión vigente de U01. Direcciones de Editar dispositivo (E00) y Registrar devolución (P01) registradas en 3.1 (PA-01). |
| Variantes | D-009A, D-009B, D-009C. Repetir el script completo por cada variante, desde PC-008. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Preparar la sesión que indica la variante (sin sesión o U01). | La sesión queda como la variante. |
| 2 | Paso | Escribir la dirección de la pantalla de la variante y presionar Enter. | La aplicación procesa la solicitud. |
| 3 | Verificación | Leer el resultado. | D-009A: solicitud de inicio de sesión. D-009B y D-009C: Acceso denegado. |
| 4 | Verificación | Buscar el formulario de edición o de devolución. | No se muestra ningún formulario. |
| 5 | Paso | Con la cuenta de control S01 en otra ventana, consultar E00 y P01. | Se ven los datos actuales. |
| 6 | Verificación | Comparar con el punto de control PC-008. | E00 no cambió y P01 sigue activo. |

**Estado final esperado:** E00 sin cambios; P01 sigue activo.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
