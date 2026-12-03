# SCR-INT-FIL-007 · Navegación con Atrás entre dos consultas del Inventario

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-FIL-007.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-FIL-007 |
| Descripción | Pasos y puntos de verificación para comprobar que después de pasar de una consulta a otra, Atrás recupera la consulta anterior completa (controles y resultados). |
| Caso asociado | INT-FIL-007 · CA-HU-027-04 |
| Antes de empezar | Punto de control PC-027 restaurado. Navegador sin sesión. |
| Variantes | D-007. Repetir el script completo por cada variante, desde PC-027. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir el Inventario y aplicar tipo = Portátil. | Se ven E01, E02 y E04. |
| 2 | Paso | Cambiar el filtro a tipo = Tableta. | Solo se ve E03 y la dirección cambia. |
| 3 | Paso | Presionar Atrás en el navegador. | La página vuelve a la dirección anterior. |
| 4 | Verificación | Revisar el control de tipo. | Muestra Portátil. |
| 5 | Verificación | Revisar las tarjetas. | Se ven E01, E02 y E04; no aparece E03. |

**Estado final esperado:** Ningún equipo cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente, la dirección observada y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
