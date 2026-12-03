# SCR-INT-INI-020 - Navegación de Inicio con teclado

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-020.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-020](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-INI-020 · HU-025/RF-025

Precondición: ambiente QA no productivo, build autorizada; no usar datos reales. D-020; Visitante y Usuario A; navegador/ambiente de ensayo y fixture restaurados.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirme ambiente, build, autorización y fixture D-020; detenga la corrida si falta alguno. | La preparación coincide con 2.3/2.6; no se ejecuta en producción. |
| 2 | Paso | Sin mouse, use Tab/Shift+Tab para recorrer controles de Inicio en cada perfil permitido. | Solo se prepara la condición de ensayo indicada. |
| 3 | Verificación | Registre orden, foco visible, nombre/propósito y activación con Enter/Espacio según el control real; compare cambios de perfil solo tras sesión válida. | Controles funcionales alcanzables y operables por teclado con foco visible; no se prescriben nombres/órdenes no definidos. |
| 4 | Verificación | Registre evidencia anonimizada y compare/restaure fixture únicamente durante una futura corrida autorizada. | No se inventan observaciones ni evidencia. |
| 5 | Verificación | Registre resultado, paso divergente e incidencia real en 3.2/4.1. | Actualmente No ejecutado; incidencia no evaluable. |

No se ha ejecutado.
