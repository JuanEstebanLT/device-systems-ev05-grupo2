# INT-FIL-002 · Filtros del Panel de préstamos representados en la dirección

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-FIL-002.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-FIL-002 |
| Nombre | Filtros del Panel de préstamos representados en la dirección |
| Descripción | Verificar que al aplicar el filtro de estado en el Panel de préstamos la dirección lo representa y se muestran solo los préstamos con ese estado. Riesgo que cubre: el personal no puede recuperar ni compartir una consulta filtrada del panel. |
| Número de orden de ejecución | 2 |
| Requerimiento asociado | RF-027 · HU-027 · CA-HU-027-01 |
| Escenario | ESC-INT-FIL-002 · Filtros del Panel de préstamos representados en la dirección · Básico |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (estado del préstamo) |
| Prioridad | Alta |
| Precondición | Punto de control PC-027 restaurado. Sesión vigente de S01. |
| Datos de entrada | D-002 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-027. |
| Resultado esperado | Al aplicar estado = Vencido la dirección cambia e incluye esa condición. El panel muestra solo P02. |
| Postcondición | Ningún préstamo cambia. |
| Evidencia requerida | Captura de la dirección y del panel filtrado. Sin contraseñas visibles. |
