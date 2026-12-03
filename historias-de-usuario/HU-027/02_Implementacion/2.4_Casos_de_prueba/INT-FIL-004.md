# INT-FIL-004 · Recuperación de filtros y resultados al recargar la página

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-FIL-004.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-FIL-004 |
| Nombre | Recuperación de filtros y resultados al recargar la página |
| Descripción | Verificar que al recargar una dirección filtrada los controles vuelven a mostrar los filtros y los resultados cumplen las mismas condiciones. Riesgo que cubre: al recargar se pierden los filtros o los controles muestran una cosa y los resultados otra. |
| Número de orden de ejecución | 4 |
| Requerimiento asociado | RF-027 · HU-027 · CA-HU-027-02 |
| Escenario | ESC-INT-FIL-004 · Recuperación de filtros y resultados al recargar la página · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Transición de estados (F1→F2) |
| Prioridad | Alta |
| Precondición | Punto de control PC-027 restaurado. Sesión según la variante: sin sesión (Inventario), S01 (Panel) o U01 (Usuarios). |
| Datos de entrada | D-004A, D-004B, D-004C de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-027. |
| Resultado esperado | Después de recargar, cada control muestra el valor aplicado y los resultados son los mismos que antes de recargar. |
| Postcondición | Ningún registro cambia. |
| Evidencia requerida | Captura antes y después de recargar, por variante. Sin contraseñas visibles. |
