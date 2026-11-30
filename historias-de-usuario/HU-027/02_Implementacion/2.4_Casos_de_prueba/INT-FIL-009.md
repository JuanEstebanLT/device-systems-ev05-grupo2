# INT-FIL-009 · Enlace filtrado del Panel abierto sin sesión

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-FIL-009.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-FIL-009 |
| Nombre | Enlace filtrado del Panel abierto sin sesión |
| Descripción | Verificar que un visitante que abre el enlace filtrado del Panel no ve datos y se le pide iniciar sesión. Riesgo que cubre: un visitante con un enlace compartido ve préstamos de otras personas. |
| Número de orden de ejecución | 9 |
| Requerimiento asociado | RF-027 · HU-027 · CA-HU-027-05; RNF-002 |
| Escenario | ESC-INT-FIL-009 · Enlace filtrado del Panel abierto sin sesión · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (R2) |
| Prioridad | Alta |
| Precondición | Punto de control PC-027 restaurado. Enlace filtrado del Panel (estado = Activo) copiado desde una sesión de S01. Navegador sin sesión (ventana privada). |
| Datos de entrada | D-009 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-027. |
| Resultado esperado | Se solicita iniciar sesión. No aparece P01 ni ningún dato, contador o nombre del Panel. |
| Postcondición | Sigue sin sesión. Ningún préstamo cambia. |
| Evidencia requerida | Captura de la pantalla obtenida. Sin contraseñas visibles. |
