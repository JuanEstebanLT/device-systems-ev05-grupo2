# INT-INI-011 - El inicio refleja cambios guardados

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-INI-011.md)

Estado del artefacto: Borrador para revisión por pares · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador y nombre | INT-INI-011 · El inicio refleja cambios guardados |
| Requerimiento/criterio | HU-025 / RF-025 · CA-HU-025-04; RNF-003 / CC-006 |
| Escenario | ESC-INT-INI-011 · El inicio refleja cambios guardados · Alterno |
| Riesgo | R-04: Cifras incoherentes o cambios no autorizados |
| Tipo/técnica | Funcional · Caja negra · partición de equivalencia/transición/tabla de decisión según 1.3 |
| Prioridad | Alta |
| Precondiciones | 1. Ambiente no productivo y procedimiento de respaldo/restauración aprobados.<br>2. Restaurar F-INI-BASE y registrar punto de control.<br>3. Acciones/reinicio autorizados y ventana coordinada. |
| Datos ficticios | D-011 · F-INI-BASE; acciones de prestar, devolver y marcar vencido en datos de ensayo; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos del caso | 1. Confirmar ambiente/perfil/fixture. 2. Registrar cambios autorizados en ensayo y recargar Inicio tras cada cambio. 3. Seguir el script asociado. 4. Comparar estado visible con datos ficticios. 5. Restaurar punto de control si aplica. |
| Resultado observable esperado | El resumen refleja cambios guardados; marcar vencido no libera el equipo. |
| Postcondición | Restaurar F-INI-BASE y dejar servicio en estado de ensayo acordado. |
| Evidencia prevista | Evidencia prevista: captura anonimizadas de estado visible; referencia al fixture; si aplica, respuesta autorizada o consulta de solo lectura. No hay evidencia capturada. |
| Estado real | No ejecutado; no hay resultado real. |
