# SCR-INT-FIL-003 · Filtros del listado de Usuarios representados en la dirección

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-FIL-003.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-FIL-003 |
| Descripción | Pasos y puntos de verificación para comprobar que al aplicar rol y estado en el listado de Usuarios la dirección los representa y se muestran solo las cuentas que cumplen ambas condiciones. |
| Caso asociado | INT-FIL-003 · CA-HU-027-01 |
| Antes de empezar | Punto de control PC-027 restaurado. Sesión vigente de U01 (el listado de Usuarios pide sesión, HU-010). |
| Variantes | D-003. Repetir el script completo por cada variante, desde PC-027. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Con la sesión de U01, abrir Usuarios. | Se ve el listado de cuentas. |
| 2 | Paso | Seleccionar rol = usuario. | El filtro queda seleccionado. |
| 3 | Paso | Seleccionar estado = activo. | El filtro queda seleccionado. |
| 4 | Paso | Presionar el botón de consulta. | El listado se actualiza. |
| 5 | Verificación | Revisar las cuentas listadas. | Solo aparecen U01 y U02; U03 (inactiva), S01 y A01 no aparecen. |
| 6 | Verificación | Revisar la barra de direcciones. | La dirección incluye rol y estado. |

**Estado final esperado:** Ninguna cuenta cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente, la dirección observada y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
