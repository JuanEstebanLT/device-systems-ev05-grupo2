# INT-INI-011 - El inicio refleja cambios guardados

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-INI-011.md) · [Datos D-011](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión por pares · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-INI-011 |
| Criterio/RNF | HU-025 / RF-025 · CA-HU-025-04; RNF-003 / CC-006 |
| Escenario/riesgo | ESC-INT-INI-011 · Cambios guardados en Inicio · R-04: cifras incoherentes |
| Técnica | Funcional, caja negra; transición de estados y comparación con punto de control. |
| Prioridad | Alta |
| Precondiciones | QA desechable; operación de Soporte autorizada; respaldo/restauración verificados. Restaurar F-INI-BASE antes de **cada** variante. Perfiles y accesos ficticios. No ejecutar si no se puede restaurar. |
| Datos | D-011 define tres variantes independientes: prestar E-001, devolver L-001/E-002 y marcar L-003 como vencido bajo la precondición indicada. |
| Pasos | 1. Capturar punto de control: inventario portátil 3/1, tableta 2/1; activos L-001/L-003=2; vencidos L-002=1. 2. Ejecutar una sola variante D-011-A, B o C. 3. Abrir/recargar Inicio y contrastar los conteos posteriores concretos del script con los registros. 4. Restaurar F-INI-BASE y verificar sus conteos antes de cambiar de variante. |
| Resultado esperado | Cada vista posterior corresponde al cambio guardado. Marcar L-003 vencido no libera E-005; al devolver L-001 se libera E-002; prestar E-001 reduce disponibilidad de portátil. |
| Postcondición/evidencia | Restaurar fixture y registrar constancia real de restauración. No hay corrida ni evidencia capturada. |
| Estado real | No ejecutado. |
