# INT-ACC-013 · Pantalla restringida informada como Acceso denegado y no como Página no encontrada

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-ACC-013.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-ACC-013 |
| Nombre | Pantalla restringida informada como Acceso denegado y no como Página no encontrada |
| Descripción | Verificar que una pantalla existente pero restringida muestra Acceso denegado, mientras una dirección que no existe muestra Página no encontrada. Riesgo que cubre: se oculta un control de acceso con página no encontrada y la persona no entiende por qué no entra. |
| Número de orden de ejecución | 13 |
| Requerimiento asociado | RF-008 · HU-008 · Regla 26; CA-HU-008-03 |
| Escenario | ESC-INT-ACC-013 · Pantalla restringida informada como Acceso denegado y no como Página no encontrada · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (pantalla existente restringida / inexistente) |
| Prioridad | Media |
| Precondición | Punto de control PC-008 restaurado. Sesión vigente de U01. Dirección inexistente de control acordada en 3.1 (PA-01). |
| Datos de entrada | D-013A, D-013B de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-008. |
| Resultado esperado | D-013A: Acceso denegado. D-013B: Página no encontrada (comportamiento de HU-009). Los dos mensajes son distintos. |
| Postcondición | Sesión de U01 vigente. Ningún registro cambia. |
| Evidencia requerida | Una captura por variante. Sin contraseñas visibles. |
