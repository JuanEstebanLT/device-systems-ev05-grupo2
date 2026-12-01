# INT-INI-025 - Resúmenes después de reiniciar servicio

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-INI-025.md)

Estado del artefacto: Borrador para revisión por pares · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador y nombre | INT-INI-025 · Resúmenes después de reiniciar servicio |
| Requerimiento/criterio | HU-025 / RF-025 · RNF-003 / CC-004, CC-006 (prueba complementaria) |
| Escenario | ESC-INT-INI-025 · Resúmenes después de reiniciar servicio · Calidad complementaria |
| Justificación | Prueba complementaria de calidad, no flujo funcional explícito de HU-025: verifica persistencia e integridad tras reiniciar el servicio conforme a RNF-003/CC-006; no se cuenta como cobertura funcional de CA-04. |
| Riesgo | R-04: Cifras incoherentes o cambios no autorizados |
| Tipo/técnica | No funcional · Caja negra · partición de equivalencia/transición/tabla de decisión según 1.3 |
| Prioridad | Alta |
| Precondiciones | 1. Ambiente no productivo y procedimiento de respaldo/restauración aprobados.<br>2. Restaurar F-INI-BASE y registrar punto de control.<br>3. Acciones/reinicio autorizados y ventana coordinada. |
| Datos ficticios | D-025 · F-INI-BASE persistente; reinicio coordinado de ensayo; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos del caso | 1. Confirmar ambiente/perfil/fixture. 2. Capturar resumen, reiniciar servicio en ventana aprobada y volver a consultar. 3. Seguir el script asociado. 4. Comparar estado visible con datos ficticios. 5. Restaurar punto de control si aplica. |
| Resultado observable esperado | Registros y estados se conservan y los resúmenes siguen coincidiendo. |
| Postcondición | Restaurar F-INI-BASE y dejar servicio en estado de ensayo acordado. |
| Evidencia prevista | Evidencia prevista: captura anonimizadas de estado visible; referencia al fixture; si aplica, respuesta autorizada o consulta de solo lectura. No hay evidencia capturada. |
| Estado real | No ejecutado; no hay resultado real. |
