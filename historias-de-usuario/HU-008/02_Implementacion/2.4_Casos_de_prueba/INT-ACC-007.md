# INT-ACC-007 · Apertura de Registrar dispositivo con rol de soporte o administrador

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-ACC-007.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-ACC-007 |
| Nombre | Apertura de Registrar dispositivo con rol de soporte o administrador |
| Descripción | Verificar que soporte y administrador abren Registrar dispositivo desde el menú con su formulario disponible. Riesgo que cubre: personal autorizado no puede trabajar porque se le niega una pantalla permitida. |
| Número de orden de ejecución | 7 |
| Requerimiento asociado | RF-008 · HU-008 · CA-HU-008-04 |
| Escenario | ESC-INT-ACC-007 · Apertura de Registrar dispositivo con rol de soporte o administrador · Básico |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (R4) |
| Prioridad | Alta |
| Precondición | Punto de control PC-008 restaurado. Sesión vigente de S01 o de A01, según la variante. |
| Datos de entrada | D-007A, D-007B de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-008. |
| Resultado esperado | Se abre Registrar dispositivo con su formulario. No aparece Acceso denegado ni la solicitud de ingreso. |
| Postcondición | No se envía el formulario; el inventario no cambia. |
| Evidencia requerida | Captura de la pantalla abierta por variante. Sin contraseñas visibles. |
