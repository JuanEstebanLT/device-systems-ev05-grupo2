# SCR-INT-NAV-008 · Iniciar sesión con sesión vigente

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-NAV-008.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Nombre | SCR-INT-NAV-008 |
| Descripción | Comprobar iniciar sesión con sesión vigente |
| Caso asociado | INT-NAV-008 · CA-HU-007-05 |
| Antes de empezar | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Sesión vigente de U01, S01 o A01 según D-008A/B/C; aislar cada perfil. |
| Variantes | D-008A; D-008B; D-008C; consultar [datos](../2.3_Datos_de_prueba.md) y repetir cada fila independientemente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Verificación | Confirmar sesión vigente del rol indicado. | Identidad y rol corresponden al dato. |
| 2 | Paso | Abrir la dirección real de Iniciar sesión. | Se redirige a Inicio. |
| 3 | Verificación | Inspeccionar la pantalla final. | No se presenta formulario de ingreso; se conserva el perfil. |

**Al terminar:** Sesión vigente. Registrar resultado observado, divergencia y evidencia solo cuando se ejecute en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: No ejecutado.
