# INT-ACC-003 · Retorno a Mis préstamos después de iniciar sesión como usuario

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-ACC-003.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-ACC-003 |
| Nombre | Retorno a Mis préstamos después de iniciar sesión como usuario |
| Descripción | Verificar que, si se pidió Mis préstamos sin sesión e inicia sesión una cuenta con permiso, se abre Mis préstamos. Riesgo que cubre: después de ingresar se pierde la pantalla pedida y la persona debe buscarla de nuevo. |
| Número de orden de ejecución | 3 |
| Requerimiento asociado | RF-008 · HU-008 · CA-HU-008-02 |
| Escenario | ESC-INT-ACC-003 · Retorno a Mis préstamos después de iniciar sesión como usuario · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Transición de estados (T1→T2→T3) |
| Prioridad | Alta |
| Precondición | Punto de control PC-008 restaurado. Navegador sin sesión. Cuenta U01 activa con el préstamo P01 (equipo E01). |
| Datos de entrada | D-003 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-008. |
| Resultado esperado | Al terminar el ingreso se abre Mis préstamos (no el Inicio) y se ve únicamente el préstamo P01 de U01. |
| Postcondición | Sesión de U01 vigente. Ningún registro cambia. |
| Evidencia requerida | Captura antes del ingreso (solicitud) y después (Mis préstamos abierta). Sin contraseñas visibles. |
