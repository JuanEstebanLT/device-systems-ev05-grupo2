# INT-LIS-001 - Carga inicial identificable

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-LIS-001.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador/nombre | INT-LIS-001 · Carga inicial identificable |
| Requisito y criterio | HU-029 / RF-029 · CA-HU-029-01 |
| Escenario | ESC-INT-LIS-001 · Carga inicial identificable · Básico |
| Riesgo asociado | R-01: Datos obsoletos o no devueltos como si fueran actuales |
| Tipo/técnica | Funcional · caja negra · partición/transición/decisión según 1.3 |
| Prioridad | Media |
| Precondiciones | 1. Ambiente de ensayo, listado/URL/build autorizados y acceso del perfil confirmados en 2.6; no usar producción.<br>2. Preparar fixture ficticio de la fila D-001 en 2.3.<br>3. No asumir rutas, nombres de campos/códigos; emplear solo mecanismo confirmado por el equipo. |
| Datos ficticios | D-001; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos resumidos | 1. Preparar respuesta/fixture. 2. Iniciar consulta y mantener pendiente la respuesta. 3. Seguir SCR-INT-LIS-001. 4. Comparar estado mostrado y la consulta con la fixture. |
| Resultado observable esperado | Se muestra estado de carga identificable mientras no llega respuesta; no se muestran datos previos como actuales. |
| Postcondición | La consulta solo lee; no alterar registros. Mantener el listado y permisos en el estado definido para el caso. |
| Evidencia prevista | Captura anonimizadas de estado y control; referencia a fixture; contador/inspección solo si disponible y autorizado. No hay evidencia capturada. |
| Estado real | No ejecutado; no existe resultado real. |
