# SCR-INT-LIS-007 - Reintentar vuelve a carga

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-LIS-007.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-007](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-LIS-007 · HU-029/RF-029 · R-04

Precondición: ambiente no productivo, build/listado y perfil autorizados registrados en 2.6; datos ficticios de 2.3. No usar producción ni asumir URL, payload, códigos o mensajes no acordados.

| N.º | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirme ambiente, build, listado, permisos y fixture D-007 antes de preparar la corrida. | Si falta una definición necesaria, detener; ninguna prueba se ejecuta en producción. |
| 2 | Configure D-007: solicitud inicial con error y respuesta del nuevo envío demorada. | La condición inicial corresponde a D-007; registre el estado de partida sin alterar datos ajenos al ensayo. |
| 3 | Abra el listado, espere el primer error y active Reintentar una sola vez. | Se realiza únicamente la transición prevista para INT-LIS-007. |
| 4 | Observe que el nuevo intento entra en carga identificable mientras su respuesta sigue pendiente. | El retry vuelve a estado de carga; no conserva el error anterior como estado actual ni muestra datos obsoletos. |
| 5 | Compare con la respuesta/fixture y punto de control aplicables; anote evidencia anonimizada solo durante una futura corrida autorizada. | No se declara resultado real antes de ejecutar. |
| 6 | Registre en 3.2 resultado, paso divergente, evidencia e incidencia observada; actualice 4.1 si aparece defecto. | Hasta la corrida, estado No ejecutado e incidencia no evaluable. |

No ejecutado; no hay evidencia empírica.
