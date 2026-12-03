# SCR-INT-INI-024 - Identificador de error presente y ausente

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-024.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-024](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-INI-024 · HU-025/RF-025

Precondición: ambiente QA no productivo, build autorizada; no usar datos reales. D-024; preparar dos respuestas de ensayo independientes: error con TEST-ERR-024 y error sin ID.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirme ambiente, build, autorización y fixture D-024; detenga la corrida si falta alguno. | La preparación coincide con 2.3/2.6; no se ejecuta en producción. |
| 2 | Paso | Abra Inicio para el primer caso, reciba el error con ID; restaure fixture y repita sesión/consulta con error sin ID. | Solo se prepara la condición de ensayo indicada. |
| 3 | Verificación | En el primer aviso compare el ID mostrado exactamente con TEST-ERR-024; en el segundo revise visual y anuncio accesible para confirmar ausencia de ID fabricado. | Se conserva el identificador cuando llega y no se inventa cuando falta; no asumir texto/campo no acordado. |
| 4 | Verificación | Registre evidencia anonimizada y compare/restaure fixture únicamente durante una futura corrida autorizada. | No se inventan observaciones ni evidencia. |
| 5 | Verificación | Registre resultado, paso divergente e incidencia real en 3.2/4.1. | Actualmente No ejecutado; incidencia no evaluable. |

No se ha ejecutado.
