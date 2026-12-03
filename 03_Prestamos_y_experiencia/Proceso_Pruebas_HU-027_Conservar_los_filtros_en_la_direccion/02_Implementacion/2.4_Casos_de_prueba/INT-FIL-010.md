# INT-FIL-010 · Enlace filtrado del Panel abierto con un rol sin permiso

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-FIL-010.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-FIL-010 |
| Nombre | Enlace filtrado del Panel abierto con un rol sin permiso |
| Descripción | Verificar que una persona usuaria que abre el enlace filtrado del Panel recibe Acceso denegado y no ve datos. Riesgo que cubre: una persona usuaria consulta préstamos de otras personas gracias a un enlace. |
| Número de orden de ejecución | 10 |
| Requerimiento asociado | RF-027 · HU-027 · CA-HU-027-05; RNF-002; regla 22 |
| Escenario | ESC-INT-FIL-010 · Enlace filtrado del Panel abierto con un rol sin permiso · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (R3) |
| Prioridad | Alta |
| Precondición | Punto de control PC-027 restaurado. Enlace filtrado del Panel (estado = Vencido) copiado desde una sesión de S01. Sesión vigente de U01 en otro navegador. |
| Datos de entrada | D-010 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-027. |
| Resultado esperado | Se muestra Acceso denegado. No aparece P02 ni ningún dato del Panel. Los filtros del enlace no abren el listado. |
| Postcondición | Sesión de U01 vigente. Ningún préstamo cambia. |
| Evidencia requerida | Captura de la pantalla obtenida. Sin contraseñas visibles. |
