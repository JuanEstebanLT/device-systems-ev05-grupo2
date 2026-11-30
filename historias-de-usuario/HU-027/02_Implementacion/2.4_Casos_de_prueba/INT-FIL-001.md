# INT-FIL-001 · Filtros del Inventario representados en la dirección

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-FIL-001.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-FIL-001 |
| Nombre | Filtros del Inventario representados en la dirección |
| Descripción | Verificar que al aplicar filtros en el Inventario la dirección cambia para representarlos y el listado muestra solo las coincidencias. Riesgo que cubre: la consulta no se puede recuperar ni compartir porque la dirección no cambia. |
| Número de orden de ejecución | 1 |
| Requerimiento asociado | RF-027 · HU-027 · CA-HU-027-01 |
| Escenario | ESC-INT-FIL-001 · Filtros del Inventario representados en la dirección · Básico |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (listado público) |
| Prioridad | Alta |
| Precondición | Punto de control PC-027 restaurado. Navegador sin sesión (el Inventario es público). |
| Datos de entrada | D-001 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-027. |
| Resultado esperado | La dirección cambia al aplicar tipo = Portátil y disponibilidad = Disponible, e incluye esas condiciones. El listado muestra solo E01. |
| Postcondición | Ningún equipo cambia. Sigue sin sesión. |
| Evidencia requerida | Captura de la dirección antes y después de aplicar los filtros y de las tarjetas mostradas. Sin contraseñas visibles. |
