# SCR-INT-LIS-009 - Reintento exitoso vacío

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-LIS-009.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-009](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-LIS-009 · HU-029/RF-029 · R-02

Precondición: ambiente no productivo, build/listado y perfil autorizados registrados en 2.6; datos ficticios de 2.3. No usar producción ni asumir URL, payload, códigos o mensajes no acordados.

| N.º | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirme ambiente, build, listado, permisos y fixture D-009 antes de preparar la corrida. | Si falta una definición necesaria, detener; ninguna prueba se ejecuta en producción. |
| 2 | Configure D-009: primer envío con error y segundo envío con respuesta exitosa de cero coincidencias. | La condición inicial corresponde a D-009; registre el estado de partida sin alterar datos ajenos al ensayo. |
| 3 | Abra el listado, confirme el error inicial y active Reintentar una vez. | Se realiza únicamente la transición prevista para INT-LIS-009. |
| 4 | Distinga el estado final de la segunda respuesta del error inicial. | Se informa vacío exitoso; no persiste el error anterior como estado vigente ni se inventan filas. |
| 5 | Compare con la respuesta/fixture y punto de control aplicables; anote evidencia anonimizada solo durante una futura corrida autorizada. | No se declara resultado real antes de ejecutar. |
| 6 | Registre en 3.2 resultado, paso divergente, evidencia e incidencia observada; actualice 4.1 si aparece defecto. | Hasta la corrida, estado No ejecutado e incidencia no evaluable. |

No ejecutado; no hay evidencia empírica.
