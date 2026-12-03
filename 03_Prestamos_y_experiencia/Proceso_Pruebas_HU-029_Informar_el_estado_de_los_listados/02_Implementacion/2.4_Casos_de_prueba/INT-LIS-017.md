# INT-LIS-017 - Estados utilizables en computador y móvil

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-LIS-017.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador/nombre | INT-LIS-017 · Estados utilizables en computador y móvil |
| Requisito y criterio | HU-029 / RF-029 · RNF-005 / CC-010 |
| Escenario | ESC-INT-LIS-017 · Estados utilizables en computador y móvil · Calidad |
| Riesgo asociado | R-07: Estado o control inaccesible/no usable |
| Tipo/técnica | No funcional · caja negra · partición/transición/decisión según 1.3 |
| Prioridad | Media |
| Precondiciones | 1. Ambiente de ensayo, listado/URL/build autorizados y acceso del perfil confirmados en 2.6; no usar producción.<br>2. Preparar fixture ficticio de la fila D-017 en 2.3.<br>3. No asumir rutas, nombres de campos/códigos; emplear solo mecanismo confirmado por el equipo. |
| Datos ficticios | D-017; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos resumidos | 1. Preparar respuesta/fixture. 2. Repetir consulta, error y retry en computador y móvil. 3. Seguir SCR-INT-LIS-017. 4. Comparar estado mostrado y la consulta con la fixture. |
| Resultado observable esperado | Mensajes y control Reintentar legibles y utilizables sin texto cortado/acción oculta. |
| Postcondición | La consulta solo lee; no alterar registros. Mantener el listado y permisos en el estado definido para el caso. |
| Evidencia prevista | Captura anonimizadas de estado y control; referencia a fixture; contador/inspección solo si disponible y autorizado. No hay evidencia capturada. |
| Estado real | No ejecutado; no existe resultado real. |
