# SCR-INT-NAV-006 · Eliminación restringida por historial

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-NAV-006.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Nombre | SCR-INT-NAV-006 |
| Descripción | Comprobar eliminación restringida por historial |
| Caso asociado | INT-NAV-006 · CA-HU-007-04 |
| Antes de empezar | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Sesión vigente de A01, rol administrador; preparar E01, E02 o E03 con el préstamo correspondiente a D-006A/B/C, conservando registro previo. Confirmar permiso de uso de datos descartables y disponibilidad de restauración. |
| Variantes | D-006A; D-006B; D-006C; consultar [datos](../2.3_Datos_de_prueba.md) y repetir cada fila independientemente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Paso | Consultar el equipo indicado y su préstamo. | Ambos registros existen y coinciden con el punto de control. |
| 2 | Paso | Solicitar eliminación del equipo. | Si la interfaz permite iniciar la acción, solicita confirmación; si informa la restricción antes, registrar el mensaje y pasar a las verificaciones. |
| 3 | Paso | Confirmar solo si se presenta confirmación. | La operación no elimina el equipo con historial. |
| 4 | Verificación | Verificar el mensaje de restricción. | Se explica la existencia de préstamos asociados. |
| 5 | Verificación | Consultar nuevamente el inventario. | El equipo permanece. |
| 6 | Verificación | Consultar nuevamente el historial. | El préstamo conserva identidad y estado. |

**Al terminar:** Equipo y préstamo sin cambios. Repetir con cada variante de forma independiente. Registrar resultado observado, divergencia y evidencia solo cuando se ejecute en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: No ejecutado.
