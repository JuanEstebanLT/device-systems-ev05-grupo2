# SCR-INT-INI-016 - Separación de datos al cambiar usuario

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-016.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-016](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-INI-016 · HU-025/RF-025

Precondición: ambiente QA no productivo, build autorizada; no usar datos reales. D-016; F-INI-BASE; mismo navegador, sesiones consecutivas Visitante, A y B.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirme ambiente, build, autorización y fixture D-016; detenga la corrida si falta alguno. | La preparación coincide con 2.3/2.6; no se ejecuta en producción. |
| 2 | Paso | Observe Inicio como visitante; después inicie A, cierre sesión; luego inicie B. | Solo se prepara la condición de ensayo indicada. |
| 3 | Verificación | Tras cada cambio recargue Inicio y contraste: A solo L-001 propio (L-002 sujeto PA-01); B L-003 propio; nunca datos propios ajenos ni datos de sesión previa. | Cada vista refleja solo al perfil actual; la sesión cerrada no deja datos visibles como actuales. |
| 4 | Verificación | Registre evidencia anonimizada y compare/restaure fixture únicamente durante una futura corrida autorizada. | No se inventan observaciones ni evidencia. |
| 5 | Verificación | Registre resultado, paso divergente e incidencia real en 3.2/4.1. | Actualmente No ejecutado; incidencia no evaluable. |

No se ha ejecutado.
