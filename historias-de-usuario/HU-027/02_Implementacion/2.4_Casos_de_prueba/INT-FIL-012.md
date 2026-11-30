# INT-FIL-012 · Filtros y navegación sin cambios en los registros

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-FIL-012.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-FIL-012 |
| Nombre | Filtros y navegación sin cambios en los registros |
| Descripción | Verificar que después de aplicar filtros, recargar, abrir el enlace y usar Atrás, los equipos y préstamos quedan iguales que en el punto de control. Riesgo que cubre: recargar, abrir enlaces o retroceder dispara operaciones y cambia préstamos o equipos. |
| Número de orden de ejecución | 12 |
| Requerimiento asociado | RF-027 · HU-027 · Regla 23 |
| Escenario | ESC-INT-FIL-012 · Filtros y navegación sin cambios en los registros · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Comparación antes / después |
| Prioridad | Media |
| Precondición | Punto de control PC-027 restaurado. Sesión vigente de S01. |
| Datos de entrada | D-012 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-027. |
| Resultado esperado | Los contadores del Panel (1 activo, 1 vencido, 1 devuelto) y la disponibilidad de E01–E04 son iguales antes y después. |
| Postcondición | PC-027 sin cambios. |
| Evidencia requerida | Captura de contadores e Inventario antes y después. Sin contraseñas visibles. |
