# SCR-INT-LIS-005 - Error de consulta con respuesta

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-LIS-005.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-LIS-005 · HU-029/RF-029 · CA-HU-029-04 · ESC-INT-LIS-005 · Riesgo R-03: Error oculto o sin opción de retry
Antes de empezar: confirmar precondiciones y fixture D-005; nunca usar producción ni rutas no documentadas.
Resultado esperado: Se comunica el error y se ofrece Reintentar; no se presenta vacío exitoso ni dato simulado.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar ambiente, build, listado y permisos registrados en 2.6. | Si dato requerido falta, detener; no iniciar en producción. |
| 2 | Verificación | Restaurar la fixture indicada en 2.3 y disponer la respuesta controlada. | La condición coincide con Dato del caso y no usa valores reales. |
| 3 | Paso | Provocar respuesta de error controlada en ambiente no productivo. | Se prepara la solicitud/respuesta indicada sin inferir contrato. |
| 4 | Paso | Abrir/actualizar el listado o seleccionar Reintentar según el escenario. | Se observa la transición de estado correspondiente. |
| 5 | Verificación | Inspeccionar datos, vacío, error, identificador o accesibilidad según el caso. | El resultado observable coincide con CA/RNF asociado. |
| 6 | Verificación | Comparar con la fixture y registrar evidencia únicamente después de una futura ejecución real. | Por ahora el caso continúa No ejecutado. |

Al ejecutar en una corrida real: registrar resultado, paso divergente y evidencia en 3.2. No hay corrida actualmente.
