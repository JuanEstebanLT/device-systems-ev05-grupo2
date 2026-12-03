# SCR-INT-LIS-003 - Consulta exitosa con varios resultados

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-LIS-003.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-003](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-LIS-003 · HU-029/RF-029 · R-01

Precondición: ambiente no productivo, build/listado y perfil autorizados registrados en 2.6; datos ficticios de 2.3. No usar producción ni asumir URL, payload, códigos o mensajes no acordados.

| N.º | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirme ambiente, build, listado, permisos y fixture D-003 antes de preparar la corrida. | Si falta una definición necesaria, detener; ninguna prueba se ejecuta en producción. |
| 2 | Configure LISTA-ENSAYO-02 para devolver REG-001, REG-002 y REG-003. | La condición inicial corresponde a D-003; registre el estado de partida sin alterar datos ajenos al ensayo. |
| 3 | Abra el listado autorizado y permita que termine la consulta. | Se realiza únicamente la transición prevista para INT-LIS-003. |
| 4 | Compare conjunto y cantidad mostrados con los tres registros devueltos, sin exigir orden no definido. | Se muestran esos tres registros; no se agregan ni sustituyen filas. |
| 5 | Compare con la respuesta/fixture y punto de control aplicables; anote evidencia anonimizada solo durante una futura corrida autorizada. | No se declara resultado real antes de ejecutar. |
| 6 | Registre en 3.2 resultado, paso divergente, evidencia e incidencia observada; actualice 4.1 si aparece defecto. | Hasta la corrida, estado No ejecutado e incidencia no evaluable. |

No ejecutado; no hay evidencia empírica.
