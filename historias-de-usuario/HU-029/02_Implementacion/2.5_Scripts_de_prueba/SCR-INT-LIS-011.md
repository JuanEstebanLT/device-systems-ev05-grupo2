# SCR-INT-LIS-011 - Reintento genera nueva solicitud

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-LIS-011.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-LIS-011 · HU-029/RF-029 · CA-HU-029-05 · ESC-INT-LIS-011 · Riesgo R-04: Retry no vuelve a solicitar o no actualiza estado
Antes de empezar: confirmar precondiciones y fixture D-011; nunca usar producción ni rutas no documentadas.
Resultado esperado: Contador aumenta en uno y se repite consulta vigente; no solo se redibuja aviso.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar ambiente, build, listado y permisos registrados en 2.6. | Si dato requerido falta, detener; no iniciar en producción. |
| 2 | Verificación | Restaurar la fixture indicada en 2.3 y disponer la respuesta controlada. | La condición coincide con Dato del caso y no usa valores reales. |
| 3 | Paso | Registrar estado inicial, pulsar Reintentar una vez y observar nueva solicitud. | Se prepara la solicitud/respuesta indicada sin inferir contrato. |
| 4 | Paso | Abrir/actualizar el listado o seleccionar Reintentar según el escenario. | Se observa la transición de estado correspondiente. |
| 5 | Verificación | Comparar contador/registro de solicitud antes y después del retry. | Hay una solicitud nueva para la misma consulta vigente. |
| 6 | Verificación | Comparar con la fixture y registrar evidencia únicamente después de una futura ejecución real. | Por ahora el caso continúa No ejecutado. |

Al ejecutar en una corrida real: registrar resultado, paso divergente y evidencia en 3.2. No hay corrida actualmente.
