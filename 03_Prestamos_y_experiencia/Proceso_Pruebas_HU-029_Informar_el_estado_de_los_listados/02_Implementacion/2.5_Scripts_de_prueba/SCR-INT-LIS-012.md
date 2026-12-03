# SCR-INT-LIS-012 - Reintento no modifica registros

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-LIS-012.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-012](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-LIS-012 · HU-029/RF-029 · R-05

Precondición: ambiente no productivo, build/listado y perfil autorizados registrados en 2.6; datos ficticios de 2.3. No usar producción ni asumir URL, payload, códigos o mensajes no acordados.

| N.º | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirme ambiente, build, listado, permisos y fixture D-012 antes de preparar la corrida. | Si falta una definición necesaria, detener; ninguna prueba se ejecuta en producción. |
| 2 | Cargue el punto de control de solo lectura D-012 y anote los valores/IDs ficticios presentes antes de consultar. | La condición inicial corresponde a D-012; registre el estado de partida sin alterar datos ajenos al ensayo. |
| 3 | Provoque el error de ensayo y active Reintentar una vez. | Se realiza únicamente la transición prevista para INT-LIS-012. |
| 4 | Tome una segunda instantánea con el mismo mecanismo autorizado y compare IDs, valores y cantidad fila por fila. | Antes y después coinciden: no se creó, actualizó ni eliminó ningún registro. |
| 5 | Compare con la respuesta/fixture y punto de control aplicables; anote evidencia anonimizada solo durante una futura corrida autorizada. | No se declara resultado real antes de ejecutar. |
| 6 | Registre en 3.2 resultado, paso divergente, evidencia e incidencia observada; actualice 4.1 si aparece defecto. | Hasta la corrida, estado No ejecutado e incidencia no evaluable. |

No ejecutado; no hay evidencia empírica.
