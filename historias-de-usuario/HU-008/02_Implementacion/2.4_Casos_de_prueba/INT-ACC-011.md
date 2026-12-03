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
| Precondición | Punto de control PC-008 restaurado. Cuenta U01 activa. Cada variante se ejecuta en una ventana privada nueva, sin sesión. Sesión de la cuenta de control S01 abierta en otra ventana (no privada), separada de la de la variante, para anotar E00 y P01 antes y después. |
| Datos de entrada | D-011A, D-011B de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-008. |
| Resultado esperado | Después del ingreso no se abre la pantalla pedida y se informa Acceso denegado. La sesión de U01 queda vigente: Mis préstamos se abre desde el menú y sigue abierta al recargar la página, sin pedir un nuevo ingreso, y muestra solo P01. E00 conserva su tipo, nombre y disponibilidad, y P01 conserva su usuario (U01), su equipo (E01) y su estado (activo), comparados con la cuenta de control S01. |
| Postcondición | Sesión de U01 vigente. E00 y P01 con los mismos atributos que en PC-008. |
| Evidencia requerida | Por variante: captura de E00 y P01 antes (cuenta S01), captura después del ingreso, captura de Mis préstamos después de recargar y captura de E00 y P01 después (cuenta S01). Sin contraseñas visibles. |
