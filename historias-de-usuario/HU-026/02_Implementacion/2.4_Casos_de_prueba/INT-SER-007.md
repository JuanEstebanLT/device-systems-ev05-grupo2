# INT-SER-007 · Correlación de respuestas

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-SER-007.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-SER-007 |
| Nombre | Correlación de respuestas |
| Descripción | Verificar correlación de respuestas; riesgo: Identificador ajeno o estático. |
| Número de orden de ejecución | 7 |
| Requerimiento asociado | RF-026 · HU-026 · CA-HU-026-05; RNF-008 |
| Escenario | ESC-INT-SER-007 · Alterno |
| Tipo de prueba y técnica | Funcional / integración · transición · caja negra |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. Respuestas controladas R-A y R-B; consulta independiente mediante procedimiento de actualización confirmado. |
| Datos de entrada | D-007 de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-007: Primera consulta QA-RESP-A, segunda QA-RESP-B; versión y tiempo de cada respuesta verificables; sin mezcla de identificadores. |
| Postcondición | Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. |
| Evidencia requerida | Dos capturas y dos respuestas saneadas correlacionadas. |

Cada variante parte de su precondición; no iniciar sin ambiente confirmado. No hay ejecución acreditada.
