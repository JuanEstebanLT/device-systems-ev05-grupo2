# SCR-INT-FIL-012 · Filtros y navegación sin cambios en los registros

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-FIL-012.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-FIL-012 |
| Descripción | Pasos y puntos de verificación para comprobar que después de aplicar filtros, recargar, abrir el enlace y usar Atrás, los equipos y préstamos quedan iguales que en el punto de control. |
| Caso asociado | INT-FIL-012 · Regla 23 |
| Antes de empezar | Punto de control PC-027 restaurado. Sesión vigente de S01. |
| Variantes | D-012. Repetir el script completo por cada variante, desde PC-027. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Con S01, abrir el Panel sin filtros y anotar los contadores por estado. | 1 activo, 1 vencido y 1 devuelto. |
| 2 | Paso | Abrir el Inventario y anotar la disponibilidad de E01 a E04. | E01 y E03 disponibles; E02 y E04 no disponibles. |
| 3 | Paso | Repetir en el Panel: aplicar estado = Vencido, recargar, abrir el enlace en otra pestaña y usar Atrás. | Cada acción muestra la consulta esperada. |
| 4 | Paso | Volver al Panel sin filtros. | Se ven los contadores. |
| 5 | Verificación | Comparar contadores con el paso 1. | Son iguales. |
| 6 | Verificación | Comparar la disponibilidad del Inventario con el paso 2. | Es igual. |

**Estado final esperado:** PC-027 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente, la dirección observada y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
