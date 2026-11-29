# SCR-INT-LIS-011 - Reintento genera nueva solicitud

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-LIS-011.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-011](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-LIS-011 · HU-029/RF-029 · R-04

Precondición: ambiente no productivo, build/listado y perfil autorizados registrados en 2.6; datos ficticios de 2.3. No usar producción ni asumir URL, payload, códigos o mensajes no acordados.

| N.º | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirme ambiente, build, listado, permisos y fixture D-011 antes de preparar la corrida. | Si falta una definición necesaria, detener; ninguna prueba se ejecuta en producción. |
| 2 | En D-011 fije y registre el contador inicial N en la herramienta de ensayo autorizada para observar solicitudes; mantenga constante la consulta. | La condición inicial corresponde a D-011; registre el estado de partida sin alterar datos ajenos al ensayo. |
| 3 | Abra el listado, registre N y pulse Reintentar una sola vez después del error. | Se realiza únicamente la transición prevista para INT-LIS-011. |
| 4 | Observe con el mismo mecanismo autorizado el contador y los parámetros funcionales visibles de la consulta, sin suponer URL/payload. | El contador de ensayo pasa de N a N+1 y corresponde a una nueva solicitud para la consulta vigente; no es una métrica de producto. |
| 5 | Compare con la respuesta/fixture y punto de control aplicables; anote evidencia anonimizada solo durante una futura corrida autorizada. | No se declara resultado real antes de ejecutar. |
| 6 | Registre en 3.2 resultado, paso divergente, evidencia e incidencia observada; actualice 4.1 si aparece defecto. | Hasta la corrida, estado No ejecutado e incidencia no evaluable. |

No ejecutado; no hay evidencia empírica.
