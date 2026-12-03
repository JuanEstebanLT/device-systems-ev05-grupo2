# INT-FIL-011 · Enlace filtrado de Usuarios abierto sin sesión

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-FIL-011.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-FIL-011 |
| Nombre | Enlace filtrado de Usuarios abierto sin sesión |
| Descripción | Verificar que un visitante que abre un enlace filtrado del listado de Usuarios no ve cuentas y se le pide iniciar sesión. Riesgo que cubre: un visitante con un enlace ve las cuentas de la aplicación. |
| Número de orden de ejecución | 11 |
| Requerimiento asociado | RF-027 · HU-027 · CA-HU-027-05; RNF-002; regla 22 |
| Escenario | ESC-INT-FIL-011 · Enlace filtrado de Usuarios abierto sin sesión · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (R2) |
| Prioridad | Alta |
| Precondición | Punto de control PC-027 restaurado. Enlace filtrado de Usuarios (rol = usuario, estado = activo) copiado desde una sesión de U01. Navegador sin sesión. |
| Datos de entrada | D-011 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-027. |
| Resultado esperado | Se solicita iniciar sesión. No aparecen U01, U02 ni ninguna otra cuenta. |
| Postcondición | Sigue sin sesión. Ninguna cuenta cambia. |
| Evidencia requerida | Captura de la pantalla obtenida. Sin contraseñas visibles. |
