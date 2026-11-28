# INT-SER-004 · Fallo del servicio con respuesta

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-SER-004.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-SER-004 |
| Nombre | Fallo del servicio con respuesta |
| Descripción | Verificar fallo del servicio con respuesta; riesgo: Falso éxito o detalle interno. |
| Número de orden de ejecución | 4 |
| Requerimiento asociado | RF-026 · HU-026 · CA-HU-026-04; RF-028; RNF-001; RNF-008 |
| Escenario | ESC-INT-SER-004 · Excepción |
| Tipo de prueba y técnica | Funcional / integración · decisión · caja negra |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. Servicio QA devuelve fallo controlado R-E con ID y metadatos; no hay datos reales. |
| Datos de entrada | D-004 de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-004: Aviso comprensible; ID QA-ERR-A; sin estado correcto inventado ni marcador interno QA-ERR-DEMO; metadatos de respuesta verificables. |
| Postcondición | Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. |
| Evidencia requerida | Aviso y respuesta de error saneados. |

Cada variante parte de su precondición; no iniciar sin ambiente confirmado. No hay ejecución acreditada.
