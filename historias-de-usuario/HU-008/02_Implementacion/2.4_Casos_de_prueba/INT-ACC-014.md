# INT-ACC-014 · Operación protegida rechazada en el servicio sin cambios en los registros

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-ACC-014.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-ACC-014 |
| Nombre | Operación protegida rechazada en el servicio sin cambios en los registros |
| Descripción | Verificar que si una persona usuaria solicita al servicio el registro de un dispositivo, la operación se rechaza y ni el inventario ni el préstamo P01 cambian. Riesgo que cubre: la pantalla se bloquea pero el servicio acepta la operación de un rol sin permiso. |
| Número de orden de ejecución | 14 |
| Requerimiento asociado | RF-008 · HU-008 · RNF-002; CA-HU-008-03 |
| Escenario | ESC-INT-ACC-014 · Operación protegida rechazada en el servicio sin cambios en los registros · Excepción |
| Tipo de prueba y técnica | Funcional / autorización · Caja negra · Tabla de decisión (R3) |
| Prioridad | Alta |
| Precondición | Punto de control PC-008 restaurado. Sesión vigente de U01. Sesión de la cuenta de control S01 en otra ventana. Contrato de la operación de registro y acceso al servicio de QA confirmados (PA-04). Si no se confirman, al ejecutar el caso se registra como Bloqueado; hoy está No ejecutado. |
| Datos de entrada | D-014 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-008. |
| Resultado esperado | El servicio rechaza la operación por falta de permiso. E03 no aparece en el inventario. E00, E01 y E02 conservan su tipo, nombre y disponibilidad, y P01 conserva su usuario (U01), su equipo (E01) y su estado (activo). |
| Postcondición | Inventario y préstamos iguales a PC-008 (mismos registros y mismos atributos). Sesión de U01 vigente. |
| Evidencia requerida | Registro de la solicitud y de la respuesta del servicio (sin credenciales) y capturas del inventario y de P01 antes y después. Sin contraseñas visibles. |
