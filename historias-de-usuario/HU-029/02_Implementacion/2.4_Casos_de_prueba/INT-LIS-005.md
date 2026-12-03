# INT-LIS-005 - Error de consulta con respuesta

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-LIS-005.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador/nombre | INT-LIS-005 · Error de consulta con respuesta |
| Requisito y criterio | HU-029 / RF-029 · CA-HU-029-04 |
| Escenario | ESC-INT-LIS-005 · Error de consulta con respuesta · Excepción |
| Riesgo asociado | R-03: Error oculto o sin opción de retry |
| Tipo/técnica | Funcional · caja negra · partición/transición/decisión según 1.3 |
| Prioridad | Alta |
| Precondiciones | 1. Ambiente de ensayo, listado/URL/build autorizados y acceso del perfil confirmados en 2.6; no usar producción.<br>2. Preparar fixture ficticio de la fila D-005 en 2.3.<br>3. No asumir rutas, nombres de campos/códigos; emplear solo mecanismo confirmado por el equipo. |
| Datos ficticios | D-005; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos resumidos | 1. Preparar respuesta/fixture. 2. Provocar respuesta de error controlada en ambiente no productivo. 3. Seguir SCR-INT-LIS-005. 4. Comparar estado mostrado y la consulta con la fixture. |
| Resultado observable esperado | Se comunica el error y se ofrece Reintentar; no se presenta vacío exitoso ni dato simulado. |
| Postcondición | La consulta solo lee; no alterar registros. Mantener el listado y permisos en el estado definido para el caso. |
| Evidencia prevista | Captura anonimizadas de estado y control; referencia a fixture; contador/inspección solo si disponible y autorizado. No hay evidencia capturada. |
| Estado real | No ejecutado; no existe resultado real. |
