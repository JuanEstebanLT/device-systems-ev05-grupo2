# SCR-INT-NAV-009 · Dirección directa con rol insuficiente

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-NAV-009.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Nombre | SCR-INT-NAV-009 |
| Descripción | Comprobar dirección directa con rol insuficiente |
| Caso asociado | INT-NAV-009 · CA-HU-007-06 |
| Antes de empezar | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Sesión vigente de U01, rol usuario; E00 registrado y dirección real de edición confirmada; conservar instantánea previa y disponer de S01 o A01 para consulta autorizada en sesión separada. |
| Variantes | D-009; consultar [datos](../2.3_Datos_de_prueba.md) y repetir cada fila independientemente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Verificación | Inspeccionar las acciones disponibles para usuario. | Edición de equipos no se ofrece como autorizada. |
| 2 | Paso | Abrir directamente la dirección protegida de edición de E00. | Se aplica control de rol. |
| 3 | Verificación | Inspeccionar respuesta. | Acceso denegado; no se muestra edición ni se cierra la sesión por rol insuficiente. |
| 4 | Paso | Consultar E00 con una cuenta de control autorizada. | Registro sin cambios respecto al punto de control. |

**Al terminar:** E00 intacto; sesión del usuario no pierde vigencia por rechazo. Registrar resultado observado, divergencia y evidencia solo cuando se ejecute en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: No ejecutado.
