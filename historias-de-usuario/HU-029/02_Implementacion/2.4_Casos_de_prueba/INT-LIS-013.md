# INT-LIS-013 - Reintento conserva controles de acceso

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-LIS-013.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador/nombre | INT-LIS-013 · Reintento conserva controles de acceso |
| Requisito y criterio | HU-029 / RF-029 · CA-HU-029-05; RNF-002 / CC-002, CC-003 |
| Escenario | ESC-INT-LIS-013 · Reintento conserva controles de acceso · Calidad |
| Riesgo asociado | R-05: Retry modifica datos o evita permisos |
| Tipo/técnica | No funcional · caja negra · partición/transición/decisión según 1.3 |
| Prioridad | Alta |
| Precondiciones | 1. Ambiente de ensayo, listado/URL/build autorizados y acceso del perfil confirmados en 2.6; no usar producción.<br>2. Preparar fixture ficticio de la fila D-013 en 2.3.<br>3. No asumir rutas, nombres de campos/códigos; emplear solo mecanismo confirmado por el equipo. |
| Datos ficticios | D-013; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos resumidos | 1. Preparar respuesta/fixture. 2. Cambiar/cerrar sesión entre error y retry según escenario aprobado. 3. Seguir SCR-INT-LIS-013. 4. Comparar estado mostrado y la consulta con la fixture. |
| Resultado observable esperado | Reintento vuelve a aplicar permisos y no expone datos al perfil no autorizado. |
| Postcondición | No queda sesión privilegiada y no se modifica el listado. |
| Evidencia prevista | Captura anonimizadas de estado y control; referencia a fixture; contador/inspección solo si disponible y autorizado. No hay evidencia capturada. |
| Estado real | No ejecutado; no existe resultado real. |
