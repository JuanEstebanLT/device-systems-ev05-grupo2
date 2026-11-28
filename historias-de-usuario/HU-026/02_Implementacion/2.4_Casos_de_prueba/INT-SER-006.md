# INT-SER-006 · Límites reales de uso

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-SER-006.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-SER-006 |
| Nombre | Límites reales de uso |
| Descripción | Verificar límites reales de uso; riesgo: Cuota, etiqueta o unidad incorrecta. |
| Número de orden de ejecución | 6 |
| Requerimiento asociado | RF-026 · HU-026 · CA-HU-026-05; RNF-006 |
| Escenario | ESC-INT-SER-006 · Alterno |
| Tipo de prueba y técnica | Funcional / integración · equivalencia · caja negra |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. R-A completa con L0; comparar cada límite por separado sin generar carga. |
| Datos de entrada | D-006A, D-006B, D-006C, D-006D de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-006A: Ingreso: 5 solicitudes/minuto.; D-006B: Registro: 3 solicitudes/minuto.; D-006C: Consulta de usuarios: 30 solicitudes/minuto.; D-006D: Creación de préstamos: 10 solicitudes/minuto. |
| Postcondición | Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. |
| Evidencia requerida | Captura de límites y valores de respuesta saneada. |

Cada variante parte de su precondición; no iniciar sin ambiente confirmado. No hay ejecución acreditada.
