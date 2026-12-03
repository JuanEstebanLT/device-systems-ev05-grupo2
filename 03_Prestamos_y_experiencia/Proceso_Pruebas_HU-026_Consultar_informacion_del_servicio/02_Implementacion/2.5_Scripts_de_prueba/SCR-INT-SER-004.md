# SCR-INT-SER-004 · Fallo del servicio con respuesta

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-SER-004.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-SER-004 |
| Descripción | Fallo del servicio con respuesta |
| Caso asociado | INT-SER-004 · CA-HU-026-04; RF-028; RNF-001; RNF-008 |
| Antes de empezar | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. Servicio QA devuelve fallo controlado R-E con ID y metadatos; no hay datos reales. |
| Variantes | D-004; [datos de referencia](../2.3_Datos_de_prueba.md). Repetir de manera independiente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---|---|---|---|
| 1 | Paso | Configurar fallo controlado R-E mediante mecanismo autorizado. | Respuesta de fallo reproducible. |
| 2 | Paso | Expandir el bloque. | Se comunica el fallo. |
| 3 | Paso | Comparar el aviso con R-E. | ID QA-ERR-A presente, ningún éxito simulado ni detalle secreto. |
| 4 | Verificación | Verificar metadatos de la respuesta. | Versión y tiempo de atención de referencia; no se inventan. |

**Al terminar:** Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. Registrar solo resultados reales, primer paso divergente y evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
