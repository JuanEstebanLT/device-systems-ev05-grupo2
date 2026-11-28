# SCR-INT-SER-003 · Protección de datos sensibles

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-SER-003.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-SER-003 |
| Descripción | Protección de datos sensibles |
| Caso asociado | INT-SER-003 · CA-HU-026-03; RNF-001 |
| Antes de empezar | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. Ambiente QA controlado con marcadores ficticios en configuración interna, no inyectados en respuesta pública; R-A. D-003A: visitante sin sesión y marcador QA-PASS-DEMO; D-003B: sesión de U01 y marcador QA-CONFIG-DEMO. Comprobar el perfil antes de cada variante. |
| Variantes | D-003A, D-003B; [datos de referencia](../2.3_Datos_de_prueba.md). Repetir de manera independiente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---|---|---|---|
| 1 | Paso | Confirmar con administrador QA que el marcador ficticio está en el origen interno autorizado. | Marcador de la variante disponible como referencia, nunca secreto real. |
| 2 | Paso | Expandir el bloque. | Se presentan datos públicos. |
| 3 | Paso | Inspeccionar respuesta pública y contenido visible. | No contienen el marcador ni campos de contraseña legible o configuración secreta. |
| 4 | Verificación | Revisar evidencia antes de guardarla. | Solo información pública y resultados saneados. |

**Al terminar:** Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. Registrar solo resultados reales, primer paso divergente y evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
