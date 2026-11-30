# SCR-INT-ACC-010 · Misma respuesta desde el menú y desde la dirección con rol autorizado

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-ACC-010.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-ACC-010 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que con rol de soporte el Panel de préstamos se abre igual desde el menú y escribiendo su dirección. |
| Caso asociado | INT-ACC-010 · CA-HU-008-05; CA-HU-008-04 |
| Antes de empezar | Punto de control PC-008 restaurado. Sesión vigente de S01. |
| Variantes | D-010. Repetir el script completo por cada variante, desde PC-008. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Con la sesión de S01, abrir el Panel de préstamos desde el menú. | Se abre el panel. |
| 2 | Verificación | Anotar lo que muestra el panel. | P01 aparece con U01 y E01. |
| 3 | Paso | Ir al Inicio. | Se muestra el Inicio. |
| 4 | Paso | Escribir la dirección del Panel de préstamos y presionar Enter. | Se abre el panel. |
| 5 | Verificación | Comparar con lo anotado en el paso 2. | El contenido es el mismo; no hay Acceso denegado. |

**Estado final esperado:** Sesión de S01 vigente. Ningún registro cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
