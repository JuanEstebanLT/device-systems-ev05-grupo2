# INT-ACC-005 · Acceso denegado a una persona usuaria en el Panel de préstamos

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-ACC-005.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-ACC-005 |
| Nombre | Acceso denegado a una persona usuaria en el Panel de préstamos |
| Descripción | Verificar que con sesión de usuario el Panel de préstamos responde Acceso denegado, sin datos del panel y sin cerrar la sesión. Riesgo que cubre: una persona usuaria ve préstamos de otras personas; o se le cierra la sesión como si fuera inválida. |
| Número de orden de ejecución | 5 |
| Requerimiento asociado | RF-008 · HU-008 · CA-HU-008-03; reglas 24, 26 y 27 |
| Escenario | ESC-INT-ACC-005 · Acceso denegado a una persona usuaria en el Panel de préstamos · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (R3) |
| Prioridad | Alta |
| Precondición | Punto de control PC-008 restaurado. Sesión vigente de U01. |
| Datos de entrada | D-005 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-008. |
| Resultado esperado | Se muestra Acceso denegado. No aparecen préstamos ni contadores del panel. La sesión de U01 sigue vigente. |
| Postcondición | Sesión de U01 vigente. P01 sin cambios. |
| Evidencia requerida | Captura del mensaje y captura de Mis préstamos abierta después (prueba de que la sesión sigue). Sin contraseñas visibles. |
