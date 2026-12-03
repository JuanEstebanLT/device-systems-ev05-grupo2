# INT-SER-009 · Consulta sin modificación

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-SER-009.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-SER-009 |
| Nombre | Consulta sin modificación |
| Descripción | Verificar consulta sin modificación; riesgo: Alteración de registros de negocio. |
| Número de orden de ejecución | 9 |
| Requerimiento asociado | RF-026 · HU-026 · Restricción HU-026 |
| Escenario | ESC-INT-SER-009 · Alterno |
| Tipo de prueba y técnica | Funcional / integración · comparación · caja negra |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. Punto de control P0 restaurado; acceso de lectura QA autorizado, sin escrituras concurrentes. |
| Datos de entrada | D-009 de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-009: Registros U01, EQ01 y PR01 conservan los valores de P0; no se confunden logs de diagnóstico con datos de negocio. |
| Postcondición | Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. |
| Evidencia requerida | Comparación saneada antes/después de registros de negocio. |

Cada variante parte de su precondición; no iniciar sin ambiente confirmado. No hay ejecución acreditada.
