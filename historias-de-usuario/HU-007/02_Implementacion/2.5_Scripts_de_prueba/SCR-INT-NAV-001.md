# SCR-INT-NAV-001 · Menú de visitante

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-NAV-001.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Nombre | SCR-INT-NAV-001 |
| Descripción | Comprobar menú de visitante |
| Caso asociado | INT-NAV-001 · CA-HU-007-01 |
| Antes de empezar | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Sin sesión. |
| Variantes | D-001; consultar [datos](../2.3_Datos_de_prueba.md) y repetir cada fila independientemente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Paso | Abrir Inicio sin sesión. | Inicio público visible. |
| 2 | Paso | Abrir el menú. | Se muestran Inventario, historial público de equipos, Registro e Iniciar sesión. |
| 3 | Verificación | Inspeccionar opciones protegidas. | No se ofrecen como autorizadas cuenta, préstamos propios ni gestión. |

**Al terminar:** Se conserva el estado visitante. Registrar resultado observado, divergencia y evidencia solo cuando se ejecute en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: No ejecutado.
