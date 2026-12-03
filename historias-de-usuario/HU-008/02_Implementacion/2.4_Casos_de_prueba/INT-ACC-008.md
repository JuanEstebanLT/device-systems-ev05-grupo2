# INT-ACC-008 · Apertura de Mis préstamos con rol de usuario

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-ACC-008.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-ACC-008 |
| Nombre | Apertura de Mis préstamos con rol de usuario |
| Descripción | Verificar que una persona usuaria con sesión abre Mis préstamos y ve solo sus préstamos. Riesgo que cubre: la persona usuaria no puede consultar sus propios préstamos. |
| Número de orden de ejecución | 8 |
| Requerimiento asociado | RF-008 · HU-008 · CA-HU-008-04 |
| Escenario | ESC-INT-ACC-008 · Apertura de Mis préstamos con rol de usuario · Básico |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (R2) |
| Prioridad | Alta |
| Precondición | Punto de control PC-008 restaurado. Sesión vigente de U01. |
| Datos de entrada | D-008 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-008. |
| Resultado esperado | Se abre Mis préstamos con el préstamo P01 de U01 y ningún préstamo de otra persona. |
| Postcondición | Sesión de U01 vigente. Ningún registro cambia. |
| Evidencia requerida | Captura de Mis préstamos. Sin contraseñas visibles. |
