# SCR-INT-INI-021 - Anuncios del inicio con lector de pantalla

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-021.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-021](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-INI-021 · HU-025/RF-025

Precondición: ambiente QA no productivo, build autorizada; no usar datos reales. D-021; Visitante y Usuario A; respuestas de ensayo: carga, datos, vacío y error según diseño aprobado.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirme ambiente, build, autorización y fixture D-021; detenga la corrida si falta alguno. | La preparación coincide con 2.3/2.6; no se ejecuta en producción. |
| 2 | Paso | Abra Inicio con lector activo y ejecute cada estado de respuesta en una sesión por perfil. | Solo se prepara la condición de ensayo indicada. |
| 3 | Verificación | Anote anuncio de carga, encabezados/bloques, vacío y fallo; compruebe que no se anuncia un error como vacío ni contenido obsoleto. | Cada estado es distinguible y se anuncia; mensaje exacto depende de interfaz aprobada, no se inventa. |
| 4 | Verificación | Registre evidencia anonimizada y compare/restaure fixture únicamente durante una futura corrida autorizada. | No se inventan observaciones ni evidencia. |
| 5 | Verificación | Registre resultado, paso divergente e incidencia real en 3.2/4.1. | Actualmente No ejecutado; incidencia no evaluable. |

No se ha ejecutado.
