# SCR-INT-SER-006 · Límites reales de uso

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-SER-006.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-SER-006 |
| Descripción | Límites reales de uso |
| Caso asociado | INT-SER-006 · CA-HU-026-05; RNF-006 |
| Antes de empezar | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. R-A completa con L0; comparar cada límite por separado sin generar carga. |
| Variantes | D-006A, D-006B, D-006C, D-006D; [datos de referencia](../2.3_Datos_de_prueba.md). Repetir de manera independiente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---|---|---|---|
| 1 | Paso | Expandir el bloque con R-A. | Se muestran límites. |
| 2 | Paso | Identificar la operación indicada en la variante. | Etiqueta distingue la operación de las otras tres. |
| 3 | Verificación | Comparar cantidad y unidad con respuesta y regla oficial. | Coincide exactamente con el dato esperado de la variante; si discrepa, documentar divergencia. |

**Al terminar:** Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. Registrar solo resultados reales, primer paso divergente y evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
