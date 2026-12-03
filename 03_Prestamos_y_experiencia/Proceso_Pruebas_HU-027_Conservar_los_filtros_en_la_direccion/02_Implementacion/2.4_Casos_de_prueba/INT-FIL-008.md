# INT-FIL-008 · Navegación con Atrás varias veces en el Panel de préstamos

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-FIL-008.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-FIL-008 |
| Nombre | Navegación con Atrás varias veces en el Panel de préstamos |
| Descripción | Verificar que al retroceder dos veces en el Panel cada paso recupera exactamente la consulta de esa dirección. Riesgo que cubre: al retroceder varias veces se mezclan filtros de visitas distintas. |
| Número de orden de ejecución | 8 |
| Requerimiento asociado | RF-027 · HU-027 · CA-HU-027-04 |
| Escenario | ESC-INT-FIL-008 · Navegación con Atrás varias veces en el Panel de préstamos · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Transición de estados (F1→F2→F3→Atrás→Atrás) |
| Prioridad | Media |
| Precondición | Punto de control PC-027 restaurado. Sesión vigente de S01. |
| Datos de entrada | D-008 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-027. |
| Resultado esperado | Primer Atrás: estado = Vencido y solo P02. Segundo Atrás: estado = Activo y solo P01. |
| Postcondición | Ningún préstamo cambia. |
| Evidencia requerida | Captura después de cada Atrás. Sin contraseñas visibles. |
