# SCR-INT-FIL-012 · Recarga, pestaña nueva y Atrás sin cambios en cuentas, equipos ni préstamos

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-FIL-012.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-FIL-012 |
| Descripción | Pasos y puntos de verificación para comprobar que recargar, abrir la dirección filtrada en una pestaña nueva y usar Atrás no modifican las cuentas de Usuarios, los equipos ni los préstamos, comparando cada registro y sus atributos antes y después. |
| Caso asociado | INT-FIL-012 · Regla 23 |
| Antes de empezar | Punto de control PC-027 restaurado. Sesión vigente de S01 (puede leer Usuarios por la regla 28 de HU-010, el Inventario y el Panel). Cada variante hace una sola acción de navegación y se ejecuta por separado desde PC-027. Si un listado no muestra alguno de los atributos que se comparan, ese atributo se anota como no comprobado (PA-06). |
| Variantes | D-012A, D-012B, D-012C. Repetir el script completo por cada variante, desde PC-027. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Con S01, abrir Usuarios sin filtros y anotar el rol y el estado de U01, U02, U03, S01 y A01. | U01 usuario activa; U02 usuario activa; U03 usuario inactiva; S01 soporte activa; A01 administrador activa. |
| 2 | Paso | Abrir el Inventario sin filtros y anotar el tipo, la marca, la serie y la disponibilidad de E01 a E04. | E01 portátil Lenovo LNV-001 disponible; E02 portátil HP HP-002 no disponible; E03 tableta Samsung SMS-003 disponible; E04 portátil Lenovo LNV-004 no disponible. |
| 3 | Paso | Abrir el Panel sin filtros y anotar la persona, el equipo y el estado de P01 a P03, y los contadores por estado. | P01 U01 · E02 activo; P02 U02 · E04 vencido; P03 U01 · E03 devuelto; 1 activo, 1 vencido y 1 devuelto. |
| 4 | Paso | Abrir el listado de la variante y aplicar su consulta inicial. | D-012A: Panel con estado = Vencido, solo P02. D-012B: Inventario con tipo = Portátil, E01, E02 y E04. D-012C: Usuarios con rol = usuario y estado = activo, U01 y U02. |
| 5 | Paso | Solo en D-012C: cambiar estado = inactivo y presionar el botón de consulta. | Solo aparece U03. En D-012A y D-012B este paso no se hace. |
| 6 | Paso | Hacer la única acción de navegación de la variante: D-012A, recargar con F5; D-012B, abrir la dirección copiada en una pestaña nueva; D-012C, presionar Atrás. | La página se vuelve a cargar con la dirección de la variante. |
| 7 | Verificación | Revisar los controles y los resultados. | D-012A: estado = Vencido y solo P02. D-012B: en la pestaña nueva, tipo = Portátil y E01, E02 y E04. D-012C: rol = usuario, estado = activo y U01 y U02. |
| 8 | Paso | Volver a abrir Usuarios sin filtros y anotar el rol y el estado de las cinco cuentas. | Se ven las cuentas. |
| 9 | Verificación | Comparar las cuentas con el paso 1. | Son las mismas cinco cuentas, con el mismo rol y el mismo estado. |
| 10 | Paso | Volver a abrir el Inventario sin filtros y anotar los atributos de E01 a E04. | Se ven los equipos. |
| 11 | Verificación | Comparar los equipos con el paso 2. | Son los mismos cuatro equipos, con el mismo tipo, marca, serie y disponibilidad. |
| 12 | Paso | Volver a abrir el Panel sin filtros y anotar la persona, el equipo y el estado de P01 a P03, y los contadores. | Se ven los préstamos. |
| 13 | Verificación | Comparar los préstamos y los contadores con el paso 3. | Son los mismos tres préstamos, con la misma persona, el mismo equipo y el mismo estado; contadores 1/1/1. Un atributo que no se vea se anota como no comprobado (PA-06); no se da por igual solo porque coinciden los contadores. |

**Estado final esperado:** PC-027 sin cambios (mismos registros y mismos atributos).

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente, la dirección observada y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
