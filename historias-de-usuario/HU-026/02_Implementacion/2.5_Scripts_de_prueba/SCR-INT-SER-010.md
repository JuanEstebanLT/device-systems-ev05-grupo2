# SCR-INT-SER-010 · Respuesta incompleta

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-SER-010.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-SER-010 |
| Descripción | Respuesta incompleta |
| Caso asociado | INT-SER-010 · CA-HU-026-01; CA-HU-026-05 (complementario) |
| Antes de empezar | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. Respuesta controlada basada en R-A con un único campo omitido por variante; presentación exacta pendiente PA-02. |
| Variantes | D-010A, D-010B, D-010C, D-010D; [datos de referencia](../2.3_Datos_de_prueba.md). Repetir de manera independiente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---|---|---|---|
| 1 | Paso | Configurar una respuesta incompleta de la variante. | Solo falta el campo indicado. |
| 2 | Paso | Expandir bloque. | Se procesa la respuesta controlada. |
| 3 | Paso | Comparar campos visibles con respuesta. | No se inventa el dato ausente ni se anuncia información completa. |
| 4 | Verificación | Registrar presentación y contrastarla con decisión PO. | Resultado exacto pendiente de PA-02; no dar aprobación final sin aclaración. |

**Al terminar:** Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. Registrar solo resultados reales, primer paso divergente y evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
