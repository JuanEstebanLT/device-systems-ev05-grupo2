# SCR-INT-LIS-005 - Error de consulta con respuesta

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-LIS-005.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-005](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-LIS-005 · HU-029/RF-029 · R-03

Precondición: ambiente no productivo, build/listado y perfil autorizados registrados en 2.6; datos ficticios de 2.3. No usar producción ni asumir URL, payload, códigos o mensajes no acordados.

| N.º | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirme ambiente, build, listado, permisos y fixture D-005 antes de preparar la corrida. | Si falta una definición necesaria, detener; ninguna prueba se ejecuta en producción. |
| 2 | Prepare por separado la respuesta de error de D-005 con TEST-LIS-005; todavía no abra el listado. | La condición inicial corresponde a D-005; registre el estado de partida sin alterar datos ajenos al ensayo. |
| 3 | Abra el listado autorizado e inicie la consulta que recibirá esa respuesta controlada. | Se realiza únicamente la transición prevista para INT-LIS-005. |
| 4 | Observe aviso, acción Reintentar y contenido; contraste el ID con TEST-LIS-005. | Se muestra estado de error y opción de reintento; no se presenta vacío exitoso ni dato de lista simulado; ID coincide si la interfaz lo presenta. |
| 5 | Compare con la respuesta/fixture y punto de control aplicables; anote evidencia anonimizada solo durante una futura corrida autorizada. | No se declara resultado real antes de ejecutar. |
| 6 | Registre en 3.2 resultado, paso divergente, evidencia e incidencia observada; actualice 4.1 si aparece defecto. | Hasta la corrida, estado No ejecutado e incidencia no evaluable. |

No ejecutado; no hay evidencia empírica.
