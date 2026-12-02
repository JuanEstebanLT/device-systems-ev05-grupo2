# SCR-INT-INI-015 - Separación de préstamos entre personas

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-015.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-015](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado: Borrador para revisión · Ejecución: No ejecutado

Precondición: QA no productivo; F-INI-BASE restaurado; cuentas ficticias A y B en dos sesiones/perfiles independientes. L-001 pertenece a A, L-002 vencido pertenece a A, L-003 activo pertenece a B y L-004 devuelto pertenece a A. No intercambiar sesiones.

| Paso | Acción / verificación | Resultado esperado |
|---:|---|---|
| 0 | Obtener instantánea inicial autorizada de E-001..E-005 y L-001..L-004 mediante el mecanismo de QA de D-012; detener si no está autorizado. | Punto de control registrado en solo lectura con IDs, propietarios, estados, fechas y cantidades. |
| 1 | Abrir una sesión privada/aislada para Usuario A e iniciar sesión. | Sesión A activa, sin datos de B previamente cargados. |
| 2 | Abrir una segunda sesión aislada para Usuario B e iniciar sesión. | Sesión B activa e independiente de A. |
| 3 | En sesión A, abrir Inicio y anotar los IDs de préstamos visibles. | L-001 propio debe aparecer; L-003 de B y L-004 devuelto no deben aparecer como vigentes; L-002 conforme a PA-01. |
| 4 | En sesión B, abrir Inicio y anotar los IDs visibles. | L-003 propio debe aparecer; no deben aparecer L-001/L-002/L-004 de A. |
| 5 | Contrastar propietario/estado de cada ID con D-015. | Ningún registro se atribuye a otra persona. L-002 no se juzga hasta respuesta de PA-01. |
| 6 | Cerrar ambas sesiones; obtener instantánea posterior con el mismo mecanismo autorizado de D-012 y comparar IDs, propietarios, estados, fechas y cantidades con la inicial. | Instantáneas idénticas: ningún registro creado, modificado o eliminado; sin sesión compartida. |

No ejecutado. Conservar solo evidencia anonimizada en una ejecución real autorizada.
