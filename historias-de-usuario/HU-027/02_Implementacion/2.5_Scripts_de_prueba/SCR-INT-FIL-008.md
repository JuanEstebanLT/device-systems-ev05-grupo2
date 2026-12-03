# SCR-INT-FIL-008 · Navegación con Atrás varias veces en el Panel de préstamos

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-FIL-008.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-FIL-008 |
| Descripción | Pasos y puntos de verificación para comprobar que al retroceder dos veces en el Panel cada paso recupera exactamente la consulta de esa dirección. |
| Caso asociado | INT-FIL-008 · CA-HU-027-04 |
| Antes de empezar | Punto de control PC-027 restaurado. Sesión vigente de S01. |
| Variantes | D-008. Repetir el script completo por cada variante, desde PC-027. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Con S01, aplicar estado = Activo en el Panel. | Solo aparece P01. |
| 2 | Paso | Cambiar a estado = Vencido y aplicar. | Solo aparece P02. |
| 3 | Paso | Cambiar a estado = Devuelto y aplicar. | Solo aparece P03. |
| 4 | Paso | Presionar Atrás una vez. | La página vuelve a la dirección anterior. |
| 5 | Verificación | Revisar el control y el listado. | Estado = Vencido y solo P02. |
| 6 | Paso | Presionar Atrás otra vez. | La página vuelve a la dirección anterior. |
| 7 | Verificación | Revisar el control y el listado. | Estado = Activo y solo P01. |

**Estado final esperado:** Ningún préstamo cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente, la dirección observada y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
