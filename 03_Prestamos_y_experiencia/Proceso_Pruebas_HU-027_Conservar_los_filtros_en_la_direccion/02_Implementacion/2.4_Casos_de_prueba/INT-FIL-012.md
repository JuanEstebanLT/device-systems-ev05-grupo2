# INT-FIL-012 · Recarga, pestaña nueva y Atrás sin cambios en cuentas, equipos ni préstamos

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-FIL-012.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-FIL-012 |
| Nombre | Recarga, pestaña nueva y Atrás sin cambios en cuentas, equipos ni préstamos |
| Descripción | Verificar que recargar, abrir la dirección filtrada en una pestaña nueva y usar Atrás no modifican las cuentas de Usuarios, los equipos ni los préstamos, comparando cada registro y sus atributos antes y después. Riesgo que cubre: recargar, abrir un enlace o retroceder dispara una operación y cambia una cuenta, un equipo o un préstamo sin que los contadores lo muestren. |
| Número de orden de ejecución | 12 |
| Requerimiento asociado | RF-027 · HU-027 · Regla 23 |
| Escenario | ESC-INT-FIL-012 · Recarga, pestaña nueva y Atrás sin cambios en cuentas, equipos ni préstamos · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Comparación antes / después por registro y atributo |
| Prioridad | Media |
| Precondición | Punto de control PC-027 restaurado. Sesión vigente de S01 (puede leer Usuarios por la regla 28 de HU-010, el Inventario y el Panel). Cada variante hace una sola acción de navegación y se ejecuta por separado desde PC-027. Si un listado no muestra alguno de los atributos que se comparan, ese atributo se anota como no comprobado (PA-06). |
| Datos de entrada | D-012A, D-012B, D-012C de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-027. |
| Resultado esperado | La acción de la variante muestra la consulta esperada. Después, U01, U02, U03, S01 y A01 conservan su rol y su estado; E01 a E04 conservan su tipo, marca, serie y disponibilidad; P01 a P03 conservan su persona, su equipo y su estado, y los contadores siguen en 1 activo, 1 vencido y 1 devuelto. No aparecen ni desaparecen registros. |
| Postcondición | PC-027 sin cambios (mismos registros y mismos atributos). |
| Evidencia requerida | Captura de Usuarios, Inventario y Panel sin filtros antes y después (con los atributos visibles) y captura de la acción de la variante. Sin contraseñas visibles. |
