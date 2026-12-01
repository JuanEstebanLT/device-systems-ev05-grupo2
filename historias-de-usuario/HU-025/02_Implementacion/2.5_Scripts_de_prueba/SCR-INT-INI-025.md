# SCR-INT-INI-025 - Persistencia de estado después de reinicio QA

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-025.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-025](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso complementario INT-INI-025 · HU-025 · RNF-003/CC-006

Justificación: comprueba persistencia después del reinicio de QA como condición complementaria de calidad; el reinicio no es un paso funcional exigido por los CA de HU-025.

Precondición: ambiente QA no productivo, build autorizada; no usar datos reales. D-025; F-INI-BASE restaurado; coordinar reinicio en ambiente QA y ventana autorizada, con snapshot previo.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirme ambiente, build, autorización y fixture D-025; detenga la corrida si falta alguno. | La preparación coincide con 2.3/2.6; no se ejecuta en producción. |
| 2 | Paso | Capture IDs/estados E-001..E-005 y L-001..L-004; reinicie solo el servicio de prueba aprobado y vuelva a consultar. | Solo se prepara la condición de ensayo indicada. |
| 3 | Verificación | Compare snapshot posterior fila por fila y agregados (portátil 3/1, tableta 2/1; activos L-001/L-003, vencido L-002, devuelto L-004). | El reinicio de QA no cambia estado persistido; si el reinicio no está autorizado, detener, no improvisar. |
| 4 | Verificación | Registre evidencia anonimizada y compare/restaure fixture únicamente durante una futura corrida autorizada. | No se inventan observaciones ni evidencia. |
| 5 | Verificación | Registre resultado, paso divergente e incidencia real en 3.2/4.1. | Actualmente No ejecutado; incidencia no evaluable. |

No se ha ejecutado.
