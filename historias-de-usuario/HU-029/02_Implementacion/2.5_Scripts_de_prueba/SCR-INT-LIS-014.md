# SCR-INT-LIS-014 - Identificador recibido en aviso de error

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-LIS-014.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-LIS-014 · HU-029/RF-029 · RNF-008 / CC-015 · ESC-INT-LIS-014 · Riesgo R-06: Identificador incorrecto/inventado
Antes de empezar: confirmar precondiciones y fixture D-014; nunca usar producción ni rutas no documentadas.
Resultado esperado: El aviso muestra exactamente el ID recibido para relacionar atención.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar ambiente, build, listado y permisos registrados en 2.6. | Si dato requerido falta, detener; no iniciar en producción. |
| 2 | Verificación | Restaurar la fixture indicada en 2.3 y disponer la respuesta controlada. | La condición coincide con Dato del caso y no usa valores reales. |
| 3 | Paso | Solicitar listado con error que incluye identificador. | Se prepara la solicitud/respuesta indicada sin inferir contrato. |
| 4 | Paso | Abrir/actualizar el listado o seleccionar Reintentar según el escenario. | Se observa la transición de estado correspondiente. |
| 5 | Verificación | Comparar el identificador disponible en la respuesta con el aviso mostrado. | Coincide exactamente si existe; no aparece si no existe. |
| 6 | Verificación | Comparar con la fixture y registrar evidencia únicamente después de una futura ejecución real. | Por ahora el caso continúa No ejecutado. |

Al ejecutar en una corrida real: registrar resultado, paso divergente y evidencia en 3.2. No hay corrida actualmente.
