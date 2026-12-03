# INT-ACC-004 · Retorno al Panel de préstamos después de iniciar sesión con rol de soporte o administrador

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-ACC-004.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-ACC-004 |
| Nombre | Retorno al Panel de préstamos después de iniciar sesión con rol de soporte o administrador |
| Descripción | Verificar que, si se pidió el Panel de préstamos sin sesión e inicia sesión soporte o administrador, se abre el panel. Riesgo que cubre: el personal autorizado pierde la pantalla pedida al identificarse. |
| Número de orden de ejecución | 4 |
| Requerimiento asociado | RF-008 · HU-008 · CA-HU-008-02 |
| Escenario | ESC-INT-ACC-004 · Retorno al Panel de préstamos después de iniciar sesión con rol de soporte o administrador · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Transición de estados (T1→T2→T3) |
| Prioridad | Alta |
| Precondición | Punto de control PC-008 restaurado. Navegador sin sesión. Cuentas S01 y A01 activas. Cada variante se ejecuta en una ventana privada nueva. |
| Datos de entrada | D-004A, D-004B de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-008. |
| Resultado esperado | Al terminar el ingreso se abre el Panel de préstamos con el préstamo P01 visible. |
| Postcondición | Sesión de la cuenta usada vigente. Ningún registro cambia. |
| Evidencia requerida | Captura del panel abierto después del ingreso, por variante. Sin contraseñas visibles. |
