# SCR-INT-NAV-012 · Navegación en computador y móvil

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-NAV-012.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Nombre | SCR-INT-NAV-012 |
| Descripción | Comprobar navegación en computador y móvil |
| Caso asociado | INT-NAV-012 · RNF-005 |
| Antes de empezar | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Preparar visitante sin sesión o sesión vigente de U01, S01 o A01 según D-012A a H; configurar dimensión de la variante. |
| Variantes | D-012A; D-012B; D-012C; D-012D; D-012E; D-012F; D-012G; D-012H; consultar [datos](../2.3_Datos_de_prueba.md) y repetir cada fila independientemente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Paso | Configurar la ventana al tamaño indicado. | Dimensión de prueba registrada. |
| 2 | Paso | Abrir la navegación del perfil. | Menú accesible incluso si está plegado. |
| 3 | Verificación | Inspeccionar cada opción permitida según la tabla de decisión. | Textos y controles legibles, sin pérdida por desbordamiento o solapamiento. |
| 4 | Paso | Activar cada opción permitida y volver al menú. | Controles operables; no confirmar acciones destructivas ni guardar formularios. |

**Al terminar:** Datos sin cambios. Repetir por perfil y dimensión. Registrar resultado observado, divergencia y evidencia solo cuando se ejecute en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: No ejecutado.
