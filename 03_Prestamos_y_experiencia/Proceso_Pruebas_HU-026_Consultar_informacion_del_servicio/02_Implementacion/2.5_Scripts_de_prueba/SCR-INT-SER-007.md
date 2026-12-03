# SCR-INT-SER-007 · Correlación de respuestas

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-SER-007.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-SER-007 |
| Descripción | Correlación de respuestas |
| Caso asociado | INT-SER-007 · CA-HU-026-05; RNF-008 |
| Antes de empezar | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. Respuestas controladas R-A y R-B; consulta independiente mediante procedimiento de actualización confirmado. |
| Variantes | D-007; [datos de referencia](../2.3_Datos_de_prueba.md). Repetir de manera independiente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---|---|---|---|
| 1 | Paso | Solicitar primera consulta con R-A. | El bloque muestra QA-RESP-A. |
| 2 | Paso | Registrar la respuesta de referencia de la primera consulta. | Versión 1.2.3-qa y tiempo 42 ms de ejemplo disponibles. |
| 3 | Paso | Solicitar una consulta independiente con R-B. | El bloque muestra QA-RESP-B. |
| 4 | Paso | Registrar respuesta de la segunda consulta. | Versión 1.2.4-qa y tiempo 57 ms de ejemplo disponibles. |
| 5 | Verificación | Comparar cada captura con su propia respuesta. | No se cruzan identificadores ni versiones; los metadatos pertenecen a la respuesta correspondiente. |

**Al terminar:** Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. Registrar solo resultados reales, primer paso divergente y evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
