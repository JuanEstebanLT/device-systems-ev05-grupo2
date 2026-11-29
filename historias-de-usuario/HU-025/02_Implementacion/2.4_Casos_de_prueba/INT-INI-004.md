# INT-INI-004 - Inicio de soporte

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-INI-004.md) · [Datos D-004](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión por pares · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-INI-004 |
| Criterio/RNF | HU-025 / RF-025 · CA-HU-025-03; RNF-002 / CC-002 |
| Escenario/riesgo | ESC-INT-INI-004 · Inicio de soporte · R-03: resumen incompleto |
| Técnica | Funcional, caja negra; partición de equivalencia y comparación contra fixture. |
| Prioridad | Alta |
| Precondiciones | QA aprobado, F-INI-BASE restaurado y cuenta ficticia Soporte. Registrar versión/build. No iniciar si PA-02 no define qué resumen se espera o cómo se evalúa su completitud. |
| Datos | D-004: activos L-001 y L-003 (2); vencido/no devuelto L-002 (1); devuelto L-004 (1, excluido de vigentes). Últimos por fecha: L-003, L-001, L-004, L-002. |
| Pasos | 1. Confirmar perfil Soporte y punto de control. 2. Abrir/recargar Inicio. 3. Comparar inventario: portátil 3/1, tableta 2/1. 4. Contrastar contadores visibles de activos y vencidos con los IDs anteriores. 5. Si existe lista de últimos, registrar los IDs/orden que muestra y compararlos con las fechas; evaluar completitud/cantidad solo cuando PA-02 lo defina. 6. Confirmar que L-004 no cuenta como vigente. |
| Resultado esperado | Los bloques permitidos a Soporte corresponden a los registros. Oráculo de referencia: 2 activos, 1 vencido, 1 devuelto no vigente. La cantidad/formato de contadores y el alcance/orden de «últimos» permanecen parciales hasta respuesta de PA-02. |
| Postcondición/evidencia | Fixture sin cambios; capturas anonimizadas y consulta de referencia autorizada solo tras ejecución real. |
| Estado real | No ejecutado. |
