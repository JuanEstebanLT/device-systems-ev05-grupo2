# INT-ACC-009 · Dirección directa a pantallas protegidas sin el acceso necesario

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-ACC-009.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-ACC-009 |
| Nombre | Dirección directa a pantallas protegidas sin el acceso necesario |
| Descripción | Verificar que al escribir la dirección de una pantalla protegida se aplican las mismas comprobaciones de sesión y rol. Riesgo que cubre: escribir la dirección salta los controles que sí funcionan desde el menú. |
| Número de orden de ejecución | 9 |
| Requerimiento asociado | RF-008 · HU-008 · CA-HU-008-05 |
| Escenario | ESC-INT-ACC-009 · Dirección directa a pantallas protegidas sin el acceso necesario · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (R1 y R3) |
| Prioridad | Alta |
| Precondición | Punto de control PC-008 restaurado. Para D-009A sin sesión; para D-009B y D-009C sesión vigente de U01. Direcciones de Editar dispositivo (E00) y Registrar devolución (P01) registradas en 3.1 (PA-01). |
| Datos de entrada | D-009A, D-009B, D-009C de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-008. |
| Resultado esperado | Sin sesión se solicita iniciar sesión; con U01 se muestra Acceso denegado. En ninguna variante cambia E00 ni P01. |
| Postcondición | E00 sin cambios; P01 sigue activo. |
| Evidencia requerida | Captura del resultado por variante y consulta de E00 y P01 al final. Sin contraseñas visibles. |
