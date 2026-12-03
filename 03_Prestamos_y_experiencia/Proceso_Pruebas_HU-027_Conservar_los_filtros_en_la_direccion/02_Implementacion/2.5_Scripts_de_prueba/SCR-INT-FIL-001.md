# SCR-INT-FIL-001 · Filtros del Inventario representados en la dirección

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-FIL-001.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-FIL-001 |
| Descripción | Pasos y puntos de verificación para comprobar que al aplicar filtros en el Inventario la dirección cambia para representarlos y el listado muestra solo las coincidencias. |
| Caso asociado | INT-FIL-001 · CA-HU-027-01 |
| Antes de empezar | Punto de control PC-027 restaurado. Navegador sin sesión (el Inventario es público). |
| Variantes | D-001. Repetir el script completo por cada variante, desde PC-027. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir el Inventario sin sesión. | Se muestran las 4 tarjetas: E01, E02, E03 y E04. |
| 2 | Paso | Copiar la dirección que aparece en la barra del navegador. | Queda guardada la dirección sin filtros. |
| 3 | Paso | Seleccionar tipo = Portátil. | El filtro queda seleccionado. |
| 4 | Paso | Seleccionar disponibilidad = Disponible. | El filtro queda seleccionado. |
| 5 | Verificación | Mirar las tarjetas cuando termina la consulta. | Solo aparece E01. |
| 6 | Verificación | Comparar la dirección actual con la copiada en el paso 2. | La dirección cambió e incluye tipo y disponibilidad. |

**Estado final esperado:** Ningún equipo cambia. Sigue sin sesión.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente, la dirección observada y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
