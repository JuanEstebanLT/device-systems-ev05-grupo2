# SCR-INT-FIL-006 · Enlace filtrado del Panel abierto por otra persona con permiso

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-FIL-006.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-FIL-006 |
| Descripción | Pasos y puntos de verificación para comprobar que un enlace filtrado del Panel que crea S01 se puede abrir con la sesión de A01 y recupera los mismos filtros y resultados. |
| Caso asociado | INT-FIL-006 · CA-HU-027-03 |
| Antes de empezar | Punto de control PC-027 restaurado. Sesión de S01 en un navegador y sesión de A01 en otro navegador (o ventana privada). |
| Variantes | D-006. Repetir el script completo por cada variante, desde PC-027. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Con la sesión de S01, abrir el Panel y aplicar estado = Activo. | Solo aparece P01. |
| 2 | Paso | Copiar la dirección. | La dirección filtrada queda copiada. |
| 3 | Paso | En el navegador con la sesión de A01, pegar la dirección. | Se carga el Panel. |
| 4 | Verificación | Revisar el control de estado. | Muestra Activo. |
| 5 | Verificación | Revisar los préstamos. | Solo aparece P01. |

**Estado final esperado:** Ningún préstamo cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente, la dirección observada y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
