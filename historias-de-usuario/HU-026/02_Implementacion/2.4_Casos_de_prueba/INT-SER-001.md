# INT-SER-001 · Información completa con sesión

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-SER-001.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-SER-001 |
| Nombre | Información completa con sesión |
| Descripción | Verificar información completa con sesión; riesgo: Estado o versión ficticios. |
| Número de orden de ejecución | 1 |
| Requerimiento asociado | RF-026 · HU-026 · CA-HU-026-01; RNF-008 |
| Escenario | ESC-INT-SER-001 · Básico |
| Tipo de prueba y técnica | Funcional / integración · equivalencia · caja negra |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. Sesión válida U01; respuesta pública completa de referencia R-A. |
| Datos de entrada | D-001 de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-001: Estado disponible; versión 1.2.3-qa; cuatro límites L0; ID QA-RESP-A. En respuesta: versión y tiempo 42 ms (unidad de ejemplo). |
| Postcondición | Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. |
| Evidencia requerida | Captura del bloque y respuesta de red saneada. |

Cada variante parte de su precondición; no iniciar sin ambiente confirmado. No hay ejecución acreditada.
