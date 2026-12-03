# SCR-INT-INI-009 - Totales de inventario por perfil

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-009.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-009](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-INI-009 · HU-025/RF-025

Precondición: ambiente QA no productivo, build autorizada; no usar datos reales. D-009; F-INI-BASE; sesiones nuevas de Visitante, A, B y Soporte/Admin solo con permisos confirmados.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirme ambiente, build, autorización y fixture D-009; detenga la corrida si falta alguno. | La preparación coincide con 2.3/2.6; no se ejecuta en producción. |
| 2 | Paso | Para cada perfil, inicie/cierre sesión por separado y abra Inicio. | Solo se prepara la condición de ensayo indicada. |
| 3 | Verificación | Compare totals portátiles 3/1, tabletas 2/1, general 5/2 contra E-001..E-005; registre bloques ocultos por permiso. | Los totales visibles corresponden al mismo inventario; no contar estados de préstamo como equipos disponibles dos veces. |
| 4 | Verificación | Registre evidencia anonimizada y compare/restaure fixture únicamente durante una futura corrida autorizada. | No se inventan observaciones ni evidencia. |
| 5 | Verificación | Registre resultado, paso divergente e incidencia real en 3.2/4.1. | Actualmente No ejecutado; incidencia no evaluable. |

No se ha ejecutado.
