# INT-NAV-006 · Eliminación restringida por historial

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-NAV-006.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Identificador | INT-NAV-006 |
| Nombre | Eliminación restringida por historial |
| Descripción | Verificar eliminación restringida por historial; riesgo: Pérdida de historial de asignaciones. |
| Número de orden de ejecución | 6 |
| Requerimiento asociado | RF-007 · HU-007 · CA-HU-007-04 |
| Escenario | ESC-INT-NAV-006 · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia y límite: 1 préstamo |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Sesión vigente de A01, rol administrador; preparar E01, E02 o E03 con el préstamo correspondiente a D-006A/B/C, conservando registro previo. Confirmar permiso de uso de datos descartables y disponibilidad de restauración. |
| Datos de entrada | D-006A; D-006B; D-006C de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-006A: Eliminación rechazada; se informa restricción; E01 y su préstamo activo permanecen.; D-006B: Eliminación rechazada; se informa restricción; E02 y su préstamo vencido permanecen.; D-006C: Eliminación rechazada; se informa restricción; E03 y su préstamo devuelto permanecen. |
| Postcondición | Equipo y préstamo sin cambios. Repetir con cada variante de forma independiente. |
| Evidencia requerida | Mensaje de restricción e inventario/historial antes y después. |

Cada variante se ejecutaría por separado desde su precondición; si no se cumplen las condiciones, no iniciar la corrida. No hay ejecución acreditada.
