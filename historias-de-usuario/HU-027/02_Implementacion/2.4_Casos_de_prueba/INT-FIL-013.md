# INT-FIL-013 · Filtros identificables y operables con teclado

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-FIL-013.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-FIL-013 |
| Nombre | Filtros identificables y operables con teclado |
| Descripción | Verificar que los filtros del Inventario y del Panel se identifican por su nombre y se seleccionan y aplican solo con teclado. Riesgo que cubre: quien usa teclado no puede filtrar ni saber qué filtro está aplicado. |
| Número de orden de ejecución | 13 |
| Requerimiento asociado | RF-027 · HU-027 · RNF-004 |
| Escenario | ESC-INT-FIL-013 · Filtros identificables y operables con teclado · Calidad |
| Tipo de prueba y técnica | No funcional · Caja negra · Recorrido de accesibilidad |
| Prioridad | Media |
| Precondición | Punto de control PC-027 restaurado. Navegador acordado (PA-05). Para el Panel, sesión vigente de S01. |
| Datos de entrada | D-013A, D-013B de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-027. |
| Resultado esperado | Con Tab se llega a cada filtro, cada uno se identifica por su nombre, se puede seleccionar el valor con el teclado y la consulta se aplica con Enter. La dirección cambia igual que con ratón. |
| Postcondición | Ningún registro cambia. |
| Evidencia requerida | Nota del recorrido y captura del resultado por variante. Sin contraseñas visibles. |
