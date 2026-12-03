# SCR-INT-NAV-002 · Menú de usuario

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-NAV-002.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Nombre | SCR-INT-NAV-002 |
| Descripción | Comprobar menú de usuario |
| Caso asociado | INT-NAV-002 · CA-HU-007-02 |
| Antes de empezar | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Sesión vigente de U01, rol usuario; Mis préstamos disponible para la verificación. |
| Variantes | D-002; consultar [datos](../2.3_Datos_de_prueba.md) y repetir cada fila independientemente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Paso | Abrir el menú con sesión de usuario. | Menú del usuario visible. |
| 2 | Verificación | Inspeccionar las opciones de cuenta y consulta. | Cuenta, consultas, solicitud propia y Mis préstamos están disponibles. |
| 3 | Verificación | Inspeccionar opciones de gestión. | No se ofrecen gestión de equipos, panel detallado ni devoluciones. |
| 4 | Paso | Seleccionar Mis préstamos. | Se abre la función autorizada. |

**Al terminar:** Sesión de usuario permanece vigente. Registrar resultado observado, divergencia y evidencia solo cuando se ejecute en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: No ejecutado.
