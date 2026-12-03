# INT-SER-002 · Consulta pública sin sesión

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-SER-002.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-SER-002 |
| Nombre | Consulta pública sin sesión |
| Descripción | Verificar consulta pública sin sesión; riesgo: Bloque indebidamente protegido. |
| Número de orden de ejecución | 2 |
| Requerimiento asociado | RF-026 · HU-026 · CA-HU-026-02 |
| Escenario | ESC-INT-SER-002 · Alterno |
| Tipo de prueba y técnica | Funcional / sistema · decisión · caja negra |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. Ventana privada sin sesión; R-A disponible. |
| Datos de entrada | D-002 de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-002: Bloque expandible; información pública completa sin autenticación. |
| Postcondición | Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. |
| Evidencia requerida | Captura del bloque y ausencia de solicitud de ingreso. |

Cada variante parte de su precondición; no iniciar sin ambiente confirmado. No hay ejecución acreditada.
