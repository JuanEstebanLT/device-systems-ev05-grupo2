# INT-ACC-002 · Solicitud de ingreso al abrir el Panel de préstamos sin sesión

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-ACC-002.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-ACC-002 |
| Nombre | Solicitud de ingreso al abrir el Panel de préstamos sin sesión |
| Descripción | Verificar que, sin sesión, la pantalla del Panel de préstamos pide iniciar sesión y no responde con Acceso denegado. Riesgo que cubre: un visitante ve datos del panel o recibe un mensaje que confunde falta de sesión con falta de rol. |
| Número de orden de ejecución | 2 |
| Requerimiento asociado | RF-008 · HU-008 · CA-HU-008-01; regla 27 |
| Escenario | ESC-INT-ACC-002 · Solicitud de ingreso al abrir el Panel de préstamos sin sesión · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (R1) |
| Prioridad | Alta |
| Precondición | Punto de control PC-008 restaurado. Navegador sin sesión iniciada. Dirección del Panel de préstamos registrada en 3.1 (PA-01). |
| Datos de entrada | D-002 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-008. |
| Resultado esperado | Se presenta la solicitud de inicio de sesión, no Acceso denegado. No aparecen préstamos, contadores ni nombres del panel. |
| Postcondición | Sigue sin sesión. El préstamo P01 y los equipos E00–E02 no cambian. |
| Evidencia requerida | Captura de la pantalla obtenida. Sin contraseñas visibles. |
