# SCR-INT-FIL-004 · Recuperación de filtros y resultados al recargar la página

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-FIL-004.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-FIL-004 |
| Descripción | Pasos y puntos de verificación para comprobar que al recargar una dirección filtrada los controles vuelven a mostrar los filtros y los resultados cumplen las mismas condiciones. |
| Caso asociado | INT-FIL-004 · CA-HU-027-02 |
| Antes de empezar | Punto de control PC-027 restaurado. Sesión según la variante: sin sesión (Inventario), S01 (Panel) o U01 (Usuarios). |
| Variantes | D-004A, D-004B, D-004C. Repetir el script completo por cada variante, desde PC-027. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir el listado de la variante y aplicar sus filtros. | Se ven los resultados esperados de la variante. |
| 2 | Paso | Anotar los valores de los controles y los resultados. | Quedan anotados. |
| 3 | Paso | Presionar F5 (recargar). | La página se vuelve a cargar. |
| 4 | Verificación | Revisar los controles de filtro. | Muestran los mismos valores anotados en el paso 2. |
| 5 | Verificación | Revisar los resultados. | Son los mismos del paso 2. |

**Estado final esperado:** Ningún registro cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente, la dirección observada y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
