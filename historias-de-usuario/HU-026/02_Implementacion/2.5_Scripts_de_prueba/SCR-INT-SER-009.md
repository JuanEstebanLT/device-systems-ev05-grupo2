# SCR-INT-SER-009 · Consulta sin modificación

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-SER-009.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-SER-009 |
| Descripción | Consulta sin modificación |
| Caso asociado | INT-SER-009 · Restricción HU-026 |
| Antes de empezar | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. Sesión válida de U01, R-A y punto de control P0 restaurado; acceso de lectura QA autorizado, sin escrituras concurrentes. |
| Variantes | D-009; [datos de referencia](../2.3_Datos_de_prueba.md). Repetir de manera independiente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---|---|---|---|
| 1 | Paso | Obtener instantánea de lectura autorizada del punto P0. | Valores iniciales registrados. |
| 2 | Paso | Expandir bloque público con R-A. | Información disponible. |
| 3 | Paso | Obtener segunda instantánea de los mismos registros. | Valores posteriores registrados. |
| 4 | Verificación | Comparar ambas instantáneas. | No hay cambios en registros de negocio atribuibles a la consulta. |

**Al terminar:** Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. Registrar solo resultados reales, primer paso divergente y evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
