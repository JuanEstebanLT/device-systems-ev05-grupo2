# INT-LIS-011 - Reintento genera nueva solicitud

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-LIS-011.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador/nombre | INT-LIS-011 · Reintento genera nueva solicitud |
| Requisito y criterio | HU-029 / RF-029 · CA-HU-029-05 |
| Escenario | ESC-INT-LIS-011 · Reintento genera nueva solicitud · Alterno |
| Riesgo asociado | R-04: Reintentar no vuelve a solicitar o no actualiza estado |
| Tipo/técnica | Funcional · caja negra · partición/transición/decisión según 1.3 |
| Prioridad | Media |
| Precondiciones | 1. Ambiente de ensayo, listado/URL/build autorizados y acceso del perfil confirmados en 2.6; no usar producción.<br>2. Propuesta: Inventario HU-014 con perfil Soporte, pendiente PA-01 y confirmación de permisos; instrumento de ensayo pendiente en 2.6. Preparar las dos respuestas de D-011.<br>3. No asumir rutas, nombres de campos/códigos; emplear solo mecanismo confirmado por el equipo. |
| Datos ficticios | D-011; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos resumidos | 1. Preparar error inicial y éxito posterior REG-101. 2. Abrir listado y verificar aviso y botón. 3. Registrar N una sola vez y parámetros antes del clic. 4. Pulsar Reintentar una vez; comprobar N+1, parámetros idénticos y REG-101 sin aviso obsoleto. Seguir SCR-INT-LIS-011. |
| Resultado observable esperado | Aviso de error y botón Reintentar visibles antes del clic; un clic genera N+1 con parámetros idénticos; se muestra REG-101 y desaparece el aviso obsoleto. |
| Postcondición | La consulta solo lee; no alterar registros. Mantener el listado y permisos en el estado definido para el caso. |
| Evidencia prevista | Captura anonimizadas de estado y control; referencia a fixture; contador/inspección solo si disponible y autorizado. No hay evidencia capturada. |
| Estado real | No ejecutado; no existe resultado real. |
