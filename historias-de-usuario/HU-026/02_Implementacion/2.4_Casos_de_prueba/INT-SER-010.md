# INT-SER-010 · Respuesta incompleta

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-SER-010.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-SER-010 |
| Nombre | Respuesta incompleta |
| Descripción | Verificar respuesta incompleta; riesgo: Información ausente inventada. |
| Número de orden de ejecución | 10 |
| Requerimiento asociado | RF-026 · HU-026 · CA-HU-026-01; CA-HU-026-05 (complementario) |
| Escenario | ESC-INT-SER-010 · Excepción |
| Tipo de prueba y técnica | Funcional / integración · equivalencia · caja negra |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. Respuesta controlada basada en R-A con un único campo omitido por variante; presentación exacta pendiente PA-02. |
| Datos de entrada | D-010A, D-010B, D-010C, D-010D de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-010A: No inventa estado correcto ni anuncia información completa.; D-010B: No inventa versión ni anuncia información completa.; D-010C: No inventa límites ni anuncia información completa.; D-010D: No inventa identificador ni anuncia información completa. |
| Postcondición | Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. |
| Evidencia requerida | Captura y respuesta saneada que muestran ausencia del campo. |

Cada variante parte de su precondición; no iniciar sin ambiente confirmado. No hay ejecución acreditada.
