# SCR-INT-NAV-013 · Operación protegida sin permiso

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-NAV-013.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Nombre | SCR-INT-NAV-013 |
| Descripción | Comprobar operación protegida sin permiso |
| Caso asociado | INT-NAV-013 · CA-HU-007-06; RNF-002 |
| Antes de empezar | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Sesión vigente de S01, rol soporte; E00 sin préstamos; operación protegida documentada y autorizada exclusivamente en QA; conservar instantánea previa y cuenta de control A01 en sesión separada. Confirmar permiso de uso de datos descartables y disponibilidad de restauración. |
| Variantes | D-013; consultar [datos](../2.3_Datos_de_prueba.md) y repetir cada fila independientemente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Paso | Consultar E00 mediante una cuenta de control autorizada. | Equipo existente, sin préstamos. |
| 2 | Paso | Preparar la solicitud de eliminación documentada en el servicio de pruebas con sesión S01. | Solicitud dirigida exclusivamente a E00; sin credenciales de administrador. |
| 3 | Paso | Enviar la solicitud de prueba. | Servicio rechaza por autorización insuficiente. |
| 4 | Verificación | Inspeccionar respuesta. | Rechazo explícito; no se acepta eliminación. |
| 5 | Paso | Consultar E00 con cuenta de control autorizada. | Equipo y registros conservados. |

**Al terminar:** E00 intacto; no se usan servicios reales ni credenciales ajenas. Registrar resultado observado, divergencia y evidencia solo cuando se ejecute en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: No ejecutado.
