# SCR-INT-SER-005 · Fallo de conexión sin respuesta

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-SER-005.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-SER-005 |
| Descripción | Fallo de conexión sin respuesta |
| Caso asociado | INT-SER-005 · CA-HU-026-04; RF-028 |
| Antes de empezar | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. Simular pérdida de conexión solo en QA local; D-005A: visitante sin sesión; D-005B: sesión válida de U01 y consulta R-A exitosa independiente. |
| Variantes | D-005A, D-005B; [datos de referencia](../2.3_Datos_de_prueba.md). Repetir de manera independiente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---|---|---|---|
| 1 | Paso | Preparar estado inicial según variante; en B comprobar R-A antes del fallo. | Estado inicial documentado. |
| 2 | Paso | Simular desconexión mediante herramienta autorizada. | Nueva consulta no recibe respuesta. |
| 3 | Paso | Solicitar nueva consulta mediante mecanismo confirmado por PO. | Se informa fallo. |
| 4 | Verificación | Inspeccionar estado e identificador visibles. | No hay éxito actual ficticio ni ID nuevo inventado; tratamiento visual de datos previos pendiente PA-02. |

**Al terminar:** Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. Registrar solo resultados reales, primer paso divergente y evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
