# INT-ACC-012 · Consultas públicas sin solicitud de ingreso

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-ACC-012.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-ACC-012 |
| Nombre | Consultas públicas sin solicitud de ingreso |
| Descripción | Verificar que un visitante abre el Inventario y el historial de un dispositivo sin que se le pida iniciar sesión. Riesgo que cubre: el control de acceso convierte en protegidas las consultas que deben ser públicas. |
| Número de orden de ejecución | 12 |
| Requerimiento asociado | RF-008 · HU-008 · Regla 25 |
| Escenario | ESC-INT-ACC-012 · Consultas públicas sin solicitud de ingreso · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (pantalla pública / protegida) |
| Prioridad | Media |
| Precondición | Punto de control PC-008 restaurado. Navegador sin sesión. |
| Datos de entrada | D-012A, D-012B de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-008. |
| Resultado esperado | Las dos pantallas públicas se abren sin solicitud de ingreso y sin Acceso denegado. |
| Postcondición | Sigue sin sesión. Ningún registro cambia. |
| Evidencia requerida | Captura de cada pantalla. Sin contraseñas visibles. |
