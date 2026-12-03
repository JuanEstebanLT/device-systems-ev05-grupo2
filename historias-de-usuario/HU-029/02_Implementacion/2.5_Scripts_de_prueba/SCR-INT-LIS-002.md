# SCR-INT-LIS-002 - Consulta exitosa con un resultado

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-LIS-002.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-002](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-LIS-002 · HU-029/RF-029 · R-01

Precondición: ambiente no productivo, build/listado y perfil autorizados registrados en 2.6; datos ficticios de 2.3. No usar producción ni asumir URL, payload, códigos o mensajes no acordados.

| N.º | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirme ambiente, build, listado, permisos y fixture D-002 antes de preparar la corrida. | Si falta una definición necesaria, detener; ninguna prueba se ejecuta en producción. |
| 2 | Configure LISTA-ENSAYO-01 para devolver únicamente REG-001. | La condición inicial corresponde a D-002; registre el estado de partida sin alterar datos ajenos al ensayo. |
| 3 | Abra el listado autorizado y permita que termine la consulta. | Se realiza únicamente la transición prevista para INT-LIS-002. |
| 4 | Compare las filas visibles con la respuesta ficticia: REG-001 y ningún otro registro. | Se presenta REG-001 exactamente una vez; no se agregan datos no devueltos. |
| 5 | Compare con la respuesta/fixture y punto de control aplicables; anote evidencia anonimizada solo durante una futura corrida autorizada. | No se declara resultado real antes de ejecutar. |
| 6 | Registre en 3.2 resultado, paso divergente, evidencia e incidencia observada; actualice 4.1 si aparece defecto. | Hasta la corrida, estado No ejecutado e incidencia no evaluable. |

No ejecutado; no hay evidencia empírica.
