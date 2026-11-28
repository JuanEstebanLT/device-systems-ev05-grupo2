# SCR-INT-INI-011 - El inicio refleja cambios guardados

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-011.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

Caso INT-INI-011 · HU-025 · RF-025 · CA-HU-025-04; RNF-003 / CC-006 · ESC-INT-INI-011 · Riesgo R-04: Cifras incoherentes o cambios no autorizados
Antes de empezar: confirmar precondiciones, ambiente 2.6 y dato D-011; no ejecutar en producción.
Resultado esperado: El resumen refleja cambios guardados; marcar vencido no libera el equipo.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar la URL/build de ensayo y consultar que no sea producción. | El ambiente autorizado queda identificado; si falta, no iniciar. |
| 2 | Verificación | Restaurar el fixture y preparar el perfil indicado en el caso. | Datos coinciden con Dato asignado; no se exponen credenciales. |
| 3 | Paso | Registrar cambios autorizados en ensayo y recargar Inicio tras cada cambio. | La condición del escenario queda preparada en el ambiente. |
| 4 | Paso | Abrir o recargar Inicio y esperar el estado de la consulta. | Se observa el estado real de la solicitud. |
| 5 | Verificación | Inspeccionar el bloque, permiso, mensaje o fecha que indica el caso. | El resultado observable coincide con el criterio esperado, según fixture. |
| 6 | Verificación | Comparar, restaurar F-INI-BASE y dejar registro de restauración. | Fixture restaurado; no se registra resultado de ejecución. |

Al terminar una ejecución real: registrar estado, primer paso divergente e evidencia en 3.2. Actualmente no hay corrida.
