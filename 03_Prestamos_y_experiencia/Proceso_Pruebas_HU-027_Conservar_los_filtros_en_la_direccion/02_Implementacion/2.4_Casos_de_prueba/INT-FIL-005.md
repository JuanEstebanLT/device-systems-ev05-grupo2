# INT-FIL-005 · Apertura del enlace filtrado en otra pestaña con permiso

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-FIL-005.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-FIL-005 |
| Nombre | Apertura del enlace filtrado en otra pestaña con permiso |
| Descripción | Verificar que al abrir en otra pestaña la dirección filtrada se recuperan los filtros y se consulta el conjunto correspondiente. Riesgo que cubre: el enlace copiado abre el listado sin filtros y la persona debe armar de nuevo la consulta. |
| Número de orden de ejecución | 5 |
| Requerimiento asociado | RF-027 · HU-027 · CA-HU-027-03 |
| Escenario | ESC-INT-FIL-005 · Apertura del enlace filtrado en otra pestaña con permiso · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (vía: pestaña nueva) |
| Prioridad | Alta |
| Precondición | Punto de control PC-027 restaurado. Sesión según la variante: sin sesión (Inventario) o S01 (Panel). La pestaña nueva es del mismo navegador. |
| Datos de entrada | D-005A, D-005B de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-027. |
| Resultado esperado | En la pestaña nueva los controles muestran los filtros de la dirección y los resultados son los mismos que en la pestaña original. |
| Postcondición | Ningún registro cambia. |
| Evidencia requerida | Captura de las dos pestañas por variante. Sin contraseñas visibles. |
