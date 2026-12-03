# SCR-INT-NAV-011 · Navegación por teclado

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-NAV-011.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Nombre | SCR-INT-NAV-011 |
| Descripción | Comprobar navegación por teclado |
| Caso asociado | INT-NAV-011 · RNF-004 |
| Antes de empezar | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Preparar visitante sin sesión o sesión vigente de U01, S01 o A01 según D-011A/B/C/D; teclado disponible. |
| Variantes | D-011A; D-011B; D-011C; D-011D; consultar [datos](../2.3_Datos_de_prueba.md) y repetir cada fila independientemente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Paso | Situar el foco al inicio de la página. | Página del perfil disponible. |
| 2 | Paso | Recorrer opciones con Tab. | Cada control permitido es alcanzable y el foco se identifica. |
| 3 | Paso | Retroceder con Shift+Tab. | Recorrido inverso disponible. |
| 4 | Paso | Activar cada opción permitida con la tecla correspondiente al control (Enter o Espacio). | Se abre la función autorizada; para acciones destructivas solo abrir confirmación y cancelarla. |
| 5 | Paso | Regresar a la navegación para continuar. | Se pueden recorrer las opciones restantes. |

**Al terminar:** Sin modificaciones de registros; cancelar acciones de gestión. Registrar resultado observado, divergencia y evidencia solo cuando se ejecute en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: No ejecutado.
