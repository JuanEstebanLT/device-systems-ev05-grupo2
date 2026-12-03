# SCR-INT-SER-001 · Información completa con sesión

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-SER-001.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-SER-001 |
| Descripción | Información completa con sesión |
| Caso asociado | INT-SER-001 · CA-HU-026-01; RNF-008 |
| Antes de empezar | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. Sesión válida U01; respuesta pública completa de referencia R-A. |
| Variantes | D-001; [datos de referencia](../2.3_Datos_de_prueba.md). Repetir de manera independiente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---|---|---|---|
| 1 | Paso | Abrir la aplicación con U01. | Sesión válida. |
| 2 | Paso | Localizar el bloque público. | Control de expansión disponible. |
| 3 | Paso | Expandir el bloque. | Se presenta información pública. |
| 4 | Verificación | Comparar cada campo visible con R-A. | Coincidencia de estado, versión, límites e ID; verificar versión y tiempo en la respuesta, no necesariamente visibles. |

**Al terminar:** Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. Registrar solo resultados reales, primer paso divergente y evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
