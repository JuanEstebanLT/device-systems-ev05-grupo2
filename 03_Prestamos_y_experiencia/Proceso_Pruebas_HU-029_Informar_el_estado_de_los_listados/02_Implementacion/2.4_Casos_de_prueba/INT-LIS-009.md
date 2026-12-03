# INT-LIS-009 - Reintento exitoso sin coincidencias

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-LIS-009.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador/nombre | INT-LIS-009 · Reintento exitoso sin coincidencias |
| Requisito y criterio | HU-029 / RF-029 · CA-HU-029-05; CA-HU-029-03 |
| Escenario | ESC-INT-LIS-009 · Reintento exitoso sin coincidencias · Alterno |
| Riesgo asociado | R-02: Vacío confundido con fallo o viceversa |
| Tipo/técnica | Funcional · caja negra · partición/transición/decisión según 1.3 |
| Prioridad | Alta |
| Precondiciones | 1. Ambiente de ensayo, listado/URL/build autorizados y acceso del perfil confirmados en 2.6; no usar producción.<br>2. Preparar fixture ficticio de la fila D-009 en 2.3.<br>3. No asumir rutas, nombres de campos/códigos; emplear solo mecanismo confirmado por el equipo. |
| Datos ficticios | D-009; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos resumidos | 1. Preparar respuesta/fixture. 2. Reintentar; segunda respuesta exitosa sin registros. 3. Seguir SCR-INT-LIS-009. 4. Comparar estado mostrado y la consulta con la fixture. |
| Resultado observable esperado | Se informa ausencia de coincidencias, no error. |
| Postcondición | La consulta solo lee; no alterar registros. Mantener el listado y permisos en el estado definido para el caso. |
| Evidencia prevista | Captura anonimizadas de estado y control; referencia a fixture; contador/inspección solo si disponible y autorizado. No hay evidencia capturada. |
| Estado real | No ejecutado; no existe resultado real. |
