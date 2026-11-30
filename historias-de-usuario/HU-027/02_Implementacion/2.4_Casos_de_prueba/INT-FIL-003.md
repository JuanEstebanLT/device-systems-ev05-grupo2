# INT-FIL-003 · Filtros del listado de Usuarios representados en la dirección

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-FIL-003.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-FIL-003 |
| Nombre | Filtros del listado de Usuarios representados en la dirección |
| Descripción | Verificar que al aplicar rol y estado en el listado de Usuarios la dirección los representa y se muestran solo las cuentas que cumplen ambas condiciones. Riesgo que cubre: una persona autenticada no puede recuperar la consulta de usuarios que ya armó. |
| Número de orden de ejecución | 3 |
| Requerimiento asociado | RF-027 · HU-027 · CA-HU-027-01 |
| Escenario | ESC-INT-FIL-003 · Filtros del listado de Usuarios representados en la dirección · Básico |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (rol y estado de la cuenta) |
| Prioridad | Alta |
| Precondición | Punto de control PC-027 restaurado. Sesión vigente de U01 (el listado de Usuarios pide sesión, HU-010). |
| Datos de entrada | D-003 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-027. |
| Resultado esperado | Después de aplicar rol = usuario y estado = activo con el botón de consulta, la dirección incluye esas condiciones y se muestran solo U01 y U02. |
| Postcondición | Ninguna cuenta cambia. |
| Evidencia requerida | Captura de la dirección y del listado filtrado. Sin contraseñas visibles. |
