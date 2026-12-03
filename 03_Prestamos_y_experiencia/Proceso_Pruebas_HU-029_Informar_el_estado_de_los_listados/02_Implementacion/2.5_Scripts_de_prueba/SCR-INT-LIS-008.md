# SCR-INT-LIS-008 - Reintento exitoso con resultados

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-LIS-008.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-008](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-LIS-008 · HU-029/RF-029 · R-04

Precondición: ambiente no productivo, build/listado y perfil autorizados registrados en 2.6; datos ficticios de 2.3. No usar producción ni asumir URL, payload, códigos o mensajes no acordados.

| N.º | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirme ambiente, build, listado, permisos y fixture D-008 antes de preparar la corrida. | Si falta una definición necesaria, detener; ninguna prueba se ejecuta en producción. |
| 2 | Configure D-008: primera respuesta de error y segunda respuesta exitosa únicamente con REG-101. | La condición inicial corresponde a D-008; registre el estado de partida sin alterar datos ajenos al ensayo. |
| 3 | Abra el listado, confirme el primer error y seleccione Reintentar una sola vez. | Se realiza únicamente la transición prevista para INT-LIS-008. |
| 4 | Espere la segunda respuesta; compare la lista contra REG-101 y revise que el aviso de error anterior ya no se presente como vigente. | Se representa la respuesta nueva REG-101; desaparece el error obsoleto y no se conservan datos previos como actuales. |
| 5 | Compare con la respuesta/fixture y punto de control aplicables; anote evidencia anonimizada solo durante una futura corrida autorizada. | No se declara resultado real antes de ejecutar. |
| 6 | Registre en 3.2 resultado, paso divergente, evidencia e incidencia observada; actualice 4.1 si aparece defecto. | Hasta la corrida, estado No ejecutado e incidencia no evaluable. |

No ejecutado; no hay evidencia empírica.
