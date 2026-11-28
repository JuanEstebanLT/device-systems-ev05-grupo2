# INT-SER-003 · Protección de datos sensibles

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-SER-003.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-SER-003 |
| Nombre | Protección de datos sensibles |
| Descripción | Verificar protección de datos sensibles; riesgo: Divulgación de secretos. |
| Número de orden de ejecución | 3 |
| Requerimiento asociado | RF-026 · HU-026 · CA-HU-026-03; RNF-001 |
| Escenario | ESC-INT-SER-003 · Calidad |
| Tipo de prueba y técnica | No funcional / integración · equivalencia · caja negra |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. Ambiente QA controlado con marcadores ficticios en configuración interna, no inyectados en respuesta pública; R-A. D-003A: visitante sin sesión y marcador QA-PASS-DEMO; D-003B: sesión de U01 y marcador QA-CONFIG-DEMO. Comprobar el perfil antes de cada variante. |
| Datos de entrada | D-003A, D-003B de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-003A: Marcador ausente de respuesta pública y bloque.; D-003B: Marcador ausente de respuesta pública y bloque. |
| Postcondición | Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. |
| Evidencia requerida | Captura del bloque y respuesta pública saneada; registro de búsqueda de marcadores sin secretos. |

Cada variante parte de su precondición; no iniciar sin ambiente confirmado. No hay ejecución acreditada.
