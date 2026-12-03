# INT-ACC-006 · Acceso denegado a una persona usuaria en Registrar dispositivo sin cambios en el inventario

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-ACC-006.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-ACC-006 |
| Nombre | Acceso denegado a una persona usuaria en Registrar dispositivo sin cambios en el inventario |
| Descripción | Verificar que con sesión de usuario la pantalla Registrar dispositivo responde Acceso denegado y el inventario no cambia. Riesgo que cubre: una persona usuaria registra equipos o altera el inventario. |
| Número de orden de ejecución | 6 |
| Requerimiento asociado | RF-008 · HU-008 · CA-HU-008-03 |
| Escenario | ESC-INT-ACC-006 · Acceso denegado a una persona usuaria en Registrar dispositivo sin cambios en el inventario · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (R3) |
| Prioridad | Alta |
| Precondición | Punto de control PC-008 restaurado (inventario con 3 equipos: E00, E01, E02). Sesión vigente de U01. |
| Datos de entrada | D-006 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-008. |
| Resultado esperado | Se muestra Acceso denegado y no aparece el formulario de registro. El inventario sigue con los mismos 3 equipos y cada uno conserva sus atributos: E00 portátil «QA-E00» disponible, E01 tableta «QA-E01» prestada (P01) y E02 monitor «QA-E02» disponible. |
| Postcondición | Inventario igual a PC-008 (mismos equipos y mismos atributos). Sesión de U01 vigente. |
| Evidencia requerida | Captura del mensaje y captura del inventario antes y después, con los atributos de cada equipo visibles. Sin contraseñas visibles. |
