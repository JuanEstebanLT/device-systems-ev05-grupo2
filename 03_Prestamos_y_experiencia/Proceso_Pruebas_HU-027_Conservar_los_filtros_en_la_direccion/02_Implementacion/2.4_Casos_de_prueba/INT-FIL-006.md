# INT-FIL-006 · Enlace filtrado del Panel abierto por otra persona con permiso

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-FIL-006.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-FIL-006 |
| Nombre | Enlace filtrado del Panel abierto por otra persona con permiso |
| Descripción | Verificar que un enlace filtrado del Panel que crea S01 se puede abrir con la sesión de A01 y recupera los mismos filtros y resultados. Riesgo que cubre: el enlace solo sirve en la sesión de quien lo creó y no se puede compartir con el equipo. |
| Número de orden de ejecución | 6 |
| Requerimiento asociado | RF-027 · HU-027 · CA-HU-027-03 |
| Escenario | ESC-INT-FIL-006 · Enlace filtrado del Panel abierto por otra persona con permiso · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (otra sesión con permiso) |
| Prioridad | Media |
| Precondición | Punto de control PC-027 restaurado. Sesión de S01 en un navegador y sesión de A01 en otro navegador (o ventana privada). |
| Datos de entrada | D-006 de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-027. |
| Resultado esperado | Con la sesión de A01 el enlace abre el Panel con estado = Activo seleccionado y solo P01, igual que en la sesión de S01. |
| Postcondición | Ningún préstamo cambia. |
| Evidencia requerida | Captura de las dos sesiones. Sin contraseñas visibles. |
