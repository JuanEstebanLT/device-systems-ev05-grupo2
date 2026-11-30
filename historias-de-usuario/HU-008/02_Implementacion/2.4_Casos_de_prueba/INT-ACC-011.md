# INT-ACC-011 · Acceso denegado después de iniciar sesión con un rol sin permiso para el destino

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-ACC-011.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-ACC-011 |
| Nombre | Acceso denegado después de iniciar sesión con un rol sin permiso para el destino |
| Descripción | Verificar que si se pidió una pantalla de soporte sin sesión y luego ingresa una persona usuaria, no se abre y se informa Acceso denegado. Riesgo que cubre: el retorno al destino abre una pantalla restringida a quien no tiene el rol. |
| Número de orden de ejecución | 11 |
| Requerimiento asociado | RF-008 · HU-008 · CA-HU-008-06; regla 27 |
| Escenario | ESC-INT-ACC-011 · Acceso denegado después de iniciar sesión con un rol sin permiso para el destino · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Transición de estados (T1→T2→T4) |
| Prioridad | Alta |
| Precondición | Punto de control PC-008 restaurado. Navegador sin sesión. Cuenta U01 activa. Cada variante en una ventana privada nueva. |
| Datos de entrada | D-011A, D-011B de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-008. |
| Resultado esperado | Después del ingreso no se abre la pantalla pedida y se informa Acceso denegado. La sesión de U01 queda vigente y no cambia ningún registro. |
| Postcondición | Sesión de U01 vigente. E00 y P01 sin cambios. |
| Evidencia requerida | Captura después del ingreso por variante. Sin contraseñas visibles. |
