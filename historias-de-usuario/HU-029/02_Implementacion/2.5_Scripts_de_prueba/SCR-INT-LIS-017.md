# SCR-INT-LIS-017 - Estados utilizables en computador y móvil

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-LIS-017.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-017](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-LIS-017 · HU-029/RF-029 · R-07

Precondición: ambiente no productivo, build/listado y perfil autorizados registrados en 2.6; datos ficticios de 2.3. No usar producción ni asumir URL, payload, códigos o mensajes no acordados.

| N.º | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirme ambiente, build, listado, permisos y fixture D-017 antes de preparar la corrida. | Si falta una definición necesaria, detener; ninguna prueba se ejecuta en producción. |
| 2 | Prepare D-017 con la misma build, consulta y fixture; acuerde y registre los dos viewports reales antes de comenzar. | La condición inicial corresponde a D-017; registre el estado de partida sin alterar datos ajenos al ensayo. |
| 3 | En el primer viewport confirme carga, error y control; repita en el segundo sin cambiar datos/consulta. | Se realiza únicamente la transición prevista para INT-LIS-017. |
| 4 | Compare legibilidad, recorte/solapamiento, visibilidad y activación de Reintentar en ambos tamaños registrados. | Estados y acción son legibles y operables en los dos viewports acordados; no se inventan dimensiones estándar. |
| 5 | Compare con la respuesta/fixture y punto de control aplicables; anote evidencia anonimizada solo durante una futura corrida autorizada. | No se declara resultado real antes de ejecutar. |
| 6 | Registre en 3.2 resultado, paso divergente, evidencia e incidencia observada; actualice 4.1 si aparece defecto. | Hasta la corrida, estado No ejecutado e incidencia no evaluable. |

No ejecutado; no hay evidencia empírica.

PA-04: documentar los viewports que el equipo/PO acuerde; no afirmar conformidad normativa con tamaños no establecidos.
