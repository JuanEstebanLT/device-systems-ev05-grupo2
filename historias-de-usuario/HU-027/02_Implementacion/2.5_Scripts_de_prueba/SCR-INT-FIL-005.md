# SCR-INT-FIL-005 · Apertura del enlace filtrado en otra pestaña con permiso

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-FIL-005.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-FIL-005 |
| Descripción | Pasos y puntos de verificación para comprobar que al abrir en otra pestaña la dirección filtrada se recuperan los filtros y se consulta el conjunto correspondiente. |
| Caso asociado | INT-FIL-005 · CA-HU-027-03 |
| Antes de empezar | Punto de control PC-027 restaurado. Sesión según la variante: sin sesión (Inventario) o S01 (Panel). La pestaña nueva es del mismo navegador. |
| Variantes | D-005A, D-005B. Repetir el script completo por cada variante, desde PC-027. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir el listado de la variante y aplicar sus filtros. | Se ven los resultados esperados. |
| 2 | Paso | Copiar la dirección de la barra del navegador. | La dirección filtrada queda copiada. |
| 3 | Paso | Abrir una pestaña nueva y pegar la dirección. | Se carga el listado. |
| 4 | Verificación | Revisar los controles en la pestaña nueva. | Muestran los filtros de la dirección. |
| 5 | Verificación | Comparar los resultados con la pestaña original. | Son los mismos. |

**Estado final esperado:** Ningún registro cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente, la dirección observada y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
