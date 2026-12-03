# INT-ACC-001 · Solicitud de ingreso al abrir Mis préstamos sin sesión

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-ACC-001.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-ACC-001 |
| Nombre | Solicitud de ingreso al abrir Mis préstamos sin sesión |
| Descripción | Verificar que, sin sesión, la pantalla Mis préstamos no muestra contenido y se solicita iniciar sesión. Riesgo que cubre: un visitante ve préstamos de una persona autenticada. |
| Número de orden de ejecución | 1 |
| Requerimiento asociado | RF-008 · HU-008 · CA-HU-008-01 |
| Escenario | ESC-INT-ACC-001 · Solicitud de ingreso al abrir Mis préstamos sin sesión · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (R1) |
| Prioridad | Alta |
| Precondición | Punto de control PC-008 restaurado. Navegador sin sesión iniciada (ventana privada nueva). Dirección de Mis préstamos registrada en 3.1 (PA-01). |
| Datos de entrada | D-001 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-008. |
| Resultado esperado | Se presenta la solicitud de inicio de sesión. No aparece ningún préstamo ni dato de Mis préstamos. |
| Postcondición | Sigue sin sesión. No se crea ni modifica ningún registro. |
| Evidencia requerida | Captura de la pantalla obtenida y de la barra de direcciones. Sin contraseñas visibles. |
