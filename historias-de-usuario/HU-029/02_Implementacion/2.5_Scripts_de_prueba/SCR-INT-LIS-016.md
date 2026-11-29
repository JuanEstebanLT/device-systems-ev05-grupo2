# SCR-INT-LIS-016 - Estados y Reintentar accesibles

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-LIS-016.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-016](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-LIS-016 · HU-029/RF-029 · R-07

Precondición: ambiente no productivo, build/listado y perfil autorizados registrados en 2.6; datos ficticios de 2.3. No usar producción ni asumir URL, payload, códigos o mensajes no acordados.

| N.º | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirme ambiente, build, listado, permisos y fixture D-016 antes de preparar la corrida. | Si falta una definición necesaria, detener; ninguna prueba se ejecuta en producción. |
| 2 | Prepare D-016 con teclado y lector de pantalla disponibles; use perfil autorizado y respuesta demorada/error controladas. | La condición inicial corresponde a D-016; registre el estado de partida sin alterar datos ajenos al ensayo. |
| 3 | Abra listado y verifique por separado el anuncio de carga mientras la respuesta está pendiente. | Se realiza únicamente la transición prevista para INT-LIS-016. |
| 4 | Entregue respuesta de error y verifique por separado que el error se anuncia una vez y se identifica como estado actual. | Anuncio de carga y de error son perceptibles sin depender solo del color; no se duplican instrucciones contradictorias. |
| 5 | Compare con la respuesta/fixture y punto de control aplicables; anote evidencia anonimizada solo durante una futura corrida autorizada. | No se declara resultado real antes de ejecutar. |
| 6 | Registre en 3.2 resultado, paso divergente, evidencia e incidencia observada; actualice 4.1 si aparece defecto. | Hasta la corrida, estado No ejecutado e incidencia no evaluable. |

No ejecutado; no hay evidencia empírica.
