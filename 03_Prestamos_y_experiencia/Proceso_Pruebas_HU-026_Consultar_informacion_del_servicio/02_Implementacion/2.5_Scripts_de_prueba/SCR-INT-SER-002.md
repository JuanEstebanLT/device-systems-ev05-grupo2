# SCR-INT-SER-002 · Consulta pública sin sesión

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-SER-002.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-SER-002 |
| Descripción | Consulta pública sin sesión |
| Caso asociado | INT-SER-002 · CA-HU-026-02 |
| Antes de empezar | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. Ventana privada sin sesión; R-A disponible. |
| Variantes | D-002; [datos de referencia](../2.3_Datos_de_prueba.md). Repetir de manera independiente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---|---|---|---|
| 1 | Paso | Abrir aplicación en ventana privada sin sesión. | Se reconoce visitante. |
| 2 | Paso | Expandir el bloque. | Información pública accesible sin iniciar sesión. |
| 3 | Verificación | Comprobar datos visibles frente a R-A. | Coinciden los cuatro datos públicos; no hay redirección de ingreso. |

**Al terminar:** Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. Registrar solo resultados reales, primer paso divergente y evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
