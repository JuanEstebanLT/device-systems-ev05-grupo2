# SCR-INT-INI-025 - Resúmenes después de reiniciar servicio

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-025.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

Caso INT-INI-025 · HU-025 · RF-025 · CA-HU-025-04; RNF-003 / CC-004 · ESC-INT-INI-025 · Riesgo R-04: Cifras incoherentes o cambios no autorizados
Antes de empezar: confirmar precondiciones, ambiente 2.6 y dato D-025; no ejecutar en producción.
Resultado esperado: Registros y estados se conservan y los resúmenes siguen coincidiendo.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar la URL/build de ensayo y consultar que no sea producción. | El ambiente autorizado queda identificado; si falta, no iniciar. |
| 2 | Verificación | Restaurar el fixture y preparar el perfil indicado en el caso. | Datos coinciden con Dato asignado; no se exponen credenciales. |
| 3 | Paso | Capturar resumen, reiniciar servicio en ventana aprobada y volver a consultar. | La condición del escenario queda preparada en el ambiente. |
| 4 | Paso | Abrir o recargar Inicio y esperar el estado de la consulta. | Se observa el estado real de la solicitud. |
| 5 | Verificación | Inspeccionar el bloque, permiso, mensaje o fecha que indica el caso. | El resultado observable coincide con el criterio esperado, según fixture. |
| 6 | Verificación | Comparar, restaurar F-INI-BASE y dejar registro de restauración. | Fixture restaurado; no se registra resultado de ejecución. |

Al terminar una ejecución real: registrar estado, primer paso divergente e evidencia en 3.2. Actualmente no hay corrida.
