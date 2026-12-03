# INT-FIL-014 · Filtros y recuperación de la consulta en computador y teléfono móvil

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-FIL-014.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-FIL-014 |
| Nombre | Filtros y recuperación de la consulta en computador y teléfono móvil |
| Descripción | Verificar que en computador y en teléfono móvil los filtros del Inventario se ven completos, se pueden usar y se recuperan al recargar. Riesgo que cubre: en el teléfono los filtros quedan ocultos o cortados y no se ve qué consulta se recuperó. |
| Número de orden de ejecución | 14 |
| Requerimiento asociado | RF-027 · HU-027 · RNF-005; CA-HU-027-02 |
| Escenario | ESC-INT-FIL-014 · Filtros y recuperación de la consulta en computador y teléfono móvil · Calidad |
| Tipo de prueba y técnica | No funcional · Caja negra · Recorrido de adaptación |
| Prioridad | Media |
| Precondición | Punto de control PC-027 restaurado. Computador y teléfono acordados (PA-05). Sin sesión. |
| Datos de entrada | D-014A, D-014B de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-027. |
| Resultado esperado | En los dos dispositivos los filtros se leen completos, sin texto cortado ni desplazamiento horizontal. Después de recargar se ve qué filtros están aplicados. |
| Postcondición | Ningún equipo cambia. |
| Evidencia requerida | Captura por dispositivo antes y después de recargar. Sin contraseñas visibles. |
