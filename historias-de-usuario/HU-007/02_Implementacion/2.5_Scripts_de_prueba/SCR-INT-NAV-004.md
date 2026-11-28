# SCR-INT-NAV-004 · Menú de administrador

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-NAV-004.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Nombre | SCR-INT-NAV-004 |
| Descripción | Comprobar menú de administrador |
| Caso asociado | INT-NAV-004 · CA-HU-007-04 |
| Antes de empezar | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Preparar sesión según cada fila de datos (visitante sin sesión). |
| Variantes | D-004; consultar [datos](../2.3_Datos_de_prueba.md) y repetir cada fila independientemente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Paso | Abrir el menú de administrador. | Gestión de préstamos, panel y devoluciones disponibles. |
| 2 | Paso | Abrir inventario. | Inventario accesible. |
| 3 | Verificación | Inspeccionar las acciones del equipo E00. | Registrar, Editar y Eliminar dispositivo disponibles. |

**Al terminar:** No se ejecuta eliminación; equipo intacto. Registrar resultado observado, divergencia y evidencia solo cuando se ejecute en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: No ejecutado.
