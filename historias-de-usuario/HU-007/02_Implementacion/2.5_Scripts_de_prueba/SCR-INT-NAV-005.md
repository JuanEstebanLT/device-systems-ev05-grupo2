# SCR-INT-NAV-005 · Eliminación permitida y confirmada

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-NAV-005.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Nombre | SCR-INT-NAV-005 |
| Descripción | Comprobar eliminación permitida y confirmada |
| Caso asociado | INT-NAV-005 · CA-HU-007-04 |
| Antes de empezar | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Sesión vigente de A01, rol administrador; E00 sin préstamos y registro previo conservado. Confirmar permiso de uso de datos descartables y disponibilidad de restauración. |
| Variantes | D-005; consultar [datos](../2.3_Datos_de_prueba.md) y repetir cada fila independientemente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Paso | Consultar E00 en inventario. | Equipo existente y sin préstamos asociados, según punto de control. |
| 2 | Paso | Seleccionar Eliminar dispositivo. | Se solicita confirmación. |
| 3 | Paso | Confirmar eliminación. | Operación aceptada. |
| 4 | Verificación | Consultar nuevamente inventario. | E00 ya no aparece. |

**Al terminar:** Restaurar E00 desde datos de prueba autorizados antes de otra variante. Registrar resultado observado, divergencia y evidencia solo cuando se ejecute en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: No ejecutado.
