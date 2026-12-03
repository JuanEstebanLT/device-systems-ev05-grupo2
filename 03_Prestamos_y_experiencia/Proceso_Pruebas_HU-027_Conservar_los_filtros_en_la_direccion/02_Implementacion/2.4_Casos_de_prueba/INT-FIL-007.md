# INT-FIL-007 · Navegación con Atrás entre dos consultas del Inventario

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-FIL-007.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-FIL-007 |
| Nombre | Navegación con Atrás entre dos consultas del Inventario |
| Descripción | Verificar que después de pasar de una consulta a otra, Atrás recupera la consulta anterior completa (controles y resultados). Riesgo que cubre: atrás deja los controles de una consulta con los resultados de otra. |
| Número de orden de ejecución | 7 |
| Requerimiento asociado | RF-027 · HU-027 · CA-HU-027-04 |
| Escenario | ESC-INT-FIL-007 · Navegación con Atrás entre dos consultas del Inventario · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Transición de estados (F1→F2→Atrás→F1) |
| Prioridad | Alta |
| Precondición | Punto de control PC-027 restaurado. Navegador sin sesión. |
| Datos de entrada | D-007 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-027. |
| Resultado esperado | Después de Atrás, el control de tipo vuelve a Portátil y se muestran E01, E02 y E04, no la tableta E03. |
| Postcondición | Ningún equipo cambia. |
| Evidencia requerida | Captura en cada consulta y después de Atrás. Sin contraseñas visibles. |
