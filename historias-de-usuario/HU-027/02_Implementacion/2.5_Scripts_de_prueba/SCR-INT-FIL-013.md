# SCR-INT-FIL-013 · Filtros identificables y operables con teclado

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-FIL-013.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-FIL-013 |
| Descripción | Pasos y puntos de verificación para comprobar que los filtros del Inventario y del Panel se identifican por su nombre y se seleccionan y aplican solo con teclado. |
| Caso asociado | INT-FIL-013 · RNF-004 |
| Antes de empezar | Punto de control PC-027 restaurado. Navegador acordado (PA-05). Para el Panel, sesión vigente de S01. |
| Variantes | D-013A, D-013B. Repetir el script completo por cada variante, desde PC-027. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir el listado de la variante y no usar el ratón desde aquí. | El listado se muestra. |
| 2 | Paso | Recorrer con Tab hasta el primer filtro. | El foco se ve en el filtro. |
| 3 | Verificación | Leer el nombre del filtro con foco. | Se identifica (por ejemplo, Tipo o Estado). |
| 4 | Paso | Elegir el valor de la variante con las flechas y aplicar con Enter. | La consulta se aplica. |
| 5 | Verificación | Revisar resultados y dirección. | Son los mismos que al filtrar con ratón. |

**Estado final esperado:** Ningún registro cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente, la dirección observada y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
