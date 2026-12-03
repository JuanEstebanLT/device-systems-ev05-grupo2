# SCR-INT-FIL-014 · Filtros y recuperación de la consulta en computador y teléfono móvil

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-FIL-014.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-FIL-014 |
| Descripción | Pasos y puntos de verificación para comprobar que en computador y en teléfono móvil los filtros del Inventario se ven completos, se pueden usar y se recuperan al recargar. |
| Caso asociado | INT-FIL-014 · RNF-005; CA-HU-027-02 |
| Antes de empezar | Punto de control PC-027 restaurado. Computador y teléfono acordados (PA-05). Sin sesión. |
| Variantes | D-014A, D-014B. Repetir el script completo por cada variante, desde PC-027. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir el Inventario en el dispositivo de la variante. | Se muestran las tarjetas. |
| 2 | Verificación | Ubicar los filtros de tipo, marca y disponibilidad. | Se ven completos, sin texto cortado. |
| 3 | Paso | Aplicar tipo = Portátil. | Se ven E01, E02 y E04. |
| 4 | Paso | Recargar la página. | La página se vuelve a cargar. |
| 5 | Verificación | Revisar el filtro y los resultados. | Tipo = Portátil visible y los mismos 3 equipos. |

**Estado final esperado:** Ningún equipo cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente, la dirección observada y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
