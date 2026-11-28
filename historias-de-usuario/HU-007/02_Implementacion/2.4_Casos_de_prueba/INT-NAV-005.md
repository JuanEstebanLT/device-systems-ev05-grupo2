# INT-NAV-005 · Eliminación permitida y confirmada

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-NAV-005.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Identificador | INT-NAV-005 |
| Nombre | Eliminación permitida y confirmada |
| Descripción | Verificar eliminación permitida y confirmada; riesgo: Imposibilidad de retirar equipo elegible. |
| Número de orden de ejecución | 5 |
| Requerimiento asociado | RF-007 · HU-007 · CA-HU-007-04 |
| Escenario | ESC-INT-NAV-005 · Básico |
| Tipo de prueba y técnica | Funcional · Caja negra · Valor límite: 0 préstamos |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Sesión vigente de A01, rol administrador; E00 sin préstamos y registro previo conservado. Confirmar permiso de uso de datos descartables y disponibilidad de restauración. |
| Datos de entrada | D-005 de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-005: Se elimina solo tras confirmar; deja de aparecer en inventario. |
| Postcondición | Restaurar E00 desde datos de prueba autorizados antes de otra variante. |
| Evidencia requerida | Consulta previa, confirmación y consulta posterior. |

Cada variante se ejecutaría por separado desde su precondición; si no se cumplen las condiciones, no iniciar la corrida. No hay ejecución acreditada.
