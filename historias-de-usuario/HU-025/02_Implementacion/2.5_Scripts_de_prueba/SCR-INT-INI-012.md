# SCR-INT-INI-012 - Consulta de solo lectura

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-012.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-012](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

Caso INT-INI-012 · HU-025/RF-025 · dato/escenario D-012

Precondición: ambiente QA autorizado y build registrada; no usar producción. F-INI-BASE; D-012; capture snapshot de E-001..E-005 y L-001..L-004 antes de consultar.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirme ambiente no productivo, build y fixture D-012; deténgase si falta autorización/configuración. | La precondición coincide con 2.3/2.6; no se usan credenciales/datos reales. |
| 2 | Verificación | En sesión aislada para cada perfil de D-012, abra Inicio y consulte solamente los bloques permitidos. | El punto de partida queda registrado para una comparación repetible. |
| 3 | Paso | Capture el snapshot posterior con el mismo mecanismo de QA autorizado. | Se prepara únicamente la condición indicada para el escenario. |
| 4 | Paso | Compare IDs, propietario, estado, fechas/cantidades de cada fila en las instantáneas antes y después. | Todos los registros permanecen idénticos; consultar no crea, modifica ni elimina datos. |
| 5 | Verificación | Registre observaciones y evidencia anonimizada solo después de ejecutar; compare/restaure fixture cuando aplique. | Sin corrida autorizada no se informa un resultado ni se crea evidencia. |
| 6 | Verificación | Anote paso divergente/incidencia real en 3.2 y 4.1. | Actualmente No ejecutado; incidencia no evaluable. |

No se ha ejecutado.
