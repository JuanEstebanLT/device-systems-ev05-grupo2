# INT-LIS-012 - Reintento no modifica registros

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-LIS-012.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador/nombre | INT-LIS-012 · Reintento no modifica registros |
| Requisito y criterio | HU-029 / RF-029 · CA-HU-029-05 |
| Escenario | ESC-INT-LIS-012 · Reintento no modifica registros · Calidad |
| Riesgo asociado | R-05: Retry modifica datos o evita permisos |
| Tipo/técnica | No funcional · caja negra · partición/transición/decisión según 1.3 |
| Prioridad | Alta |
| Precondiciones | 1. Ambiente de ensayo, listado/URL/build autorizados y acceso del perfil confirmados en 2.6; no usar producción.<br>2. Preparar fixture ficticio de la fila D-012 en 2.3.<br>3. No asumir rutas, nombres de campos/códigos; emplear solo mecanismo confirmado por el equipo. |
| Datos ficticios | D-012; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos resumidos | 1. Preparar respuesta/fixture. 2. Comparar registros de ensayo antes y después de reintentar. 3. Seguir SCR-INT-LIS-012. 4. Comparar estado mostrado y la consulta con la fixture. |
| Resultado observable esperado | No se crean, actualizan ni eliminan registros. |
| Postcondición | Registros del punto de control permanecen idénticos; no se modifica contenido. |
| Evidencia prevista | Captura anonimizadas de estado y control; referencia a fixture; contador/inspección solo si disponible y autorizado. No hay evidencia capturada. |
| Estado real | No ejecutado; no existe resultado real. |
