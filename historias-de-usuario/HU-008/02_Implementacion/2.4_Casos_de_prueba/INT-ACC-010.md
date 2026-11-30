# INT-ACC-010 · Misma respuesta desde el menú y desde la dirección con rol autorizado

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-ACC-010.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-ACC-010 |
| Nombre | Misma respuesta desde el menú y desde la dirección con rol autorizado |
| Descripción | Verificar que con rol de soporte el Panel de préstamos se abre igual desde el menú y escribiendo su dirección. Riesgo que cubre: la dirección directa bloquea a quien sí tiene permiso o responde distinto al menú. |
| Número de orden de ejecución | 10 |
| Requerimiento asociado | RF-008 · HU-008 · CA-HU-008-05; CA-HU-008-04 |
| Escenario | ESC-INT-ACC-010 · Misma respuesta desde el menú y desde la dirección con rol autorizado · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (vía de acceso) |
| Prioridad | Media |
| Precondición | Punto de control PC-008 restaurado. Sesión vigente de S01. |
| Datos de entrada | D-010 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-008. |
| Resultado esperado | Por las dos vías se abre el Panel de préstamos con el mismo contenido (P01 visible). |
| Postcondición | Sesión de S01 vigente. Ningún registro cambia. |
| Evidencia requerida | Una captura por cada vía. Sin contraseñas visibles. |
