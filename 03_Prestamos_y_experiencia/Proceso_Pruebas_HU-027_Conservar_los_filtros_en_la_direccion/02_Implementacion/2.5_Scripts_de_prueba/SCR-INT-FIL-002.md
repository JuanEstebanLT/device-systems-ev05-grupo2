# SCR-INT-FIL-002 · Filtros del Panel de préstamos representados en la dirección

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-FIL-002.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-FIL-002 |
| Descripción | Pasos y puntos de verificación para comprobar que al aplicar el filtro de estado en el Panel de préstamos la dirección lo representa y se muestran solo los préstamos con ese estado. |
| Caso asociado | INT-FIL-002 · CA-HU-027-01 |
| Antes de empezar | Punto de control PC-027 restaurado. Sesión vigente de S01. |
| Variantes | D-002. Repetir el script completo por cada variante, desde PC-027. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Con la sesión de S01, abrir el Panel de préstamos. | Se ven P01, P02 y P03. |
| 2 | Paso | Copiar la dirección de la barra del navegador. | Queda guardada la dirección sin filtros. |
| 3 | Paso | Seleccionar estado = Vencido. | El filtro queda seleccionado. |
| 4 | Paso | Aplicar la consulta. | El panel se actualiza. |
| 5 | Verificación | Revisar los préstamos listados. | Solo aparece P02 (U02 · E04). |
| 6 | Verificación | Comparar la dirección con la del paso 2. | La dirección cambió e incluye el estado. |

**Estado final esperado:** Ningún préstamo cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente, la dirección observada y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
