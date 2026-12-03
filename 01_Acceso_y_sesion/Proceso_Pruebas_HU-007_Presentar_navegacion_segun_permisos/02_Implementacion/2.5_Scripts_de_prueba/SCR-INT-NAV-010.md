# SCR-INT-NAV-010 · Menú tras cerrar sesión

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-NAV-010.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Nombre | SCR-INT-NAV-010 |
| Descripción | Comprobar menú tras cerrar sesión |
| Caso asociado | INT-NAV-010 · CA-HU-007-07 |
| Antes de empezar | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Sesión vigente de U01, S01 o A01 según D-010A/B/C antes del cierre. |
| Variantes | D-010A; D-010B; D-010C; consultar [datos](../2.3_Datos_de_prueba.md) y repetir cada fila independientemente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Paso | Abrir menú autenticado. | Funciones del rol visibles. |
| 2 | Paso | Seleccionar Cerrar sesión. | Sesión finalizada. |
| 3 | Paso | Abrir nuevamente el menú. | Consultas públicas, Registro e Iniciar sesión; sin funciones protegidas autorizadas. |
| 4 | Paso | Abrir dirección de una función protegida previamente permitida. | Solicita inicio de sesión y no muestra contenido protegido. |

**Al terminar:** Estado visitante. Registrar resultado observado, divergencia y evidencia solo cuando se ejecute en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: No ejecutado.
