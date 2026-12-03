# INT-LIS-016 - Estados y Reintentar accesibles

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-LIS-016.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador/nombre | INT-LIS-016 · Estados y Reintentar accesibles |
| Requisito y criterio | HU-029 / RF-029 · RNF-004 / CC-007, CC-008 |
| Escenario | ESC-INT-LIS-016 · Estados y Reintentar accesibles · Calidad |
| Riesgo asociado | R-07: Estado o control inaccesible/no usable |
| Tipo/técnica | No funcional · caja negra · partición/transición/decisión según 1.3 |
| Prioridad | Media |
| Precondiciones | 1. Ambiente de ensayo, listado/URL/build autorizados y acceso del perfil confirmados en 2.6; no usar producción.<br>2. Preparar fixture ficticio de la fila D-016 en 2.3.<br>3. No asumir rutas, nombres de campos/códigos; emplear solo mecanismo confirmado por el equipo. |
| Datos ficticios | D-016; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos resumidos | 1. Preparar respuesta/fixture. 2. Verificar por separado el anuncio de carga y del error con lector de pantalla. 3. Recorrer con Tab hasta Reintentar y comprobar nombre accesible y foco visible. 4. Activar Reintentar con teclado y confirmar una nueva carga/solicitud observada con mecanismo autorizado. 5. Seguir SCR-INT-LIS-016 y contrastar con D-016. |
| Resultado observable esperado | Estado/aviso se anuncia; control tiene nombre, foco visible y se activa por teclado. |
| Postcondición | La consulta solo lee; no alterar registros. Mantener el listado y permisos en el estado definido para el caso. |
| Evidencia prevista | Captura anonimizadas de estado y control; referencia a fixture; contador/inspección solo si disponible y autorizado. No hay evidencia capturada. |
| Estado real | No ejecutado; no existe resultado real. |
