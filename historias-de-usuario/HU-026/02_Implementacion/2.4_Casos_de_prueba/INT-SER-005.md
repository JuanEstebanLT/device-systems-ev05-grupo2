# INT-SER-005 · Fallo de conexión sin respuesta

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-SER-005.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-SER-005 |
| Nombre | Fallo de conexión sin respuesta |
| Descripción | Verificar fallo de conexión sin respuesta; riesgo: Estado previo presentado como actual. |
| Número de orden de ejecución | 5 |
| Requerimiento asociado | RF-026 · HU-026 · CA-HU-026-04; RF-028 |
| Escenario | ESC-INT-SER-005 · Excepción |
| Tipo de prueba y técnica | Funcional / sistema · transición · caja negra |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. Simular pérdida de conexión solo en QA local; para B partir de consulta R-A exitosa independiente. |
| Datos de entrada | D-005A, D-005B de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-005A: Se informa fallo; sin estado correcto ni ID inventado.; D-005B: Se informa fallo actual; no presenta estado anterior como actual correcto; no inventa ID. |
| Postcondición | Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. |
| Evidencia requerida | Captura del aviso y registro de red sin respuesta. |

Cada variante parte de su precondición; no iniciar sin ambiente confirmado. No hay ejecución acreditada.
