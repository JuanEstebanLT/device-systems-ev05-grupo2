# INT-INI-007 - Estado de carga identificable

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-INI-007.md)

Estado del artefacto: Borrador para revisión por pares · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador y nombre | INT-INI-007 · Estado de carga identificable |
| Requerimiento/criterio | HU-025 / RF-025 · RNF-004; RF-029 paso 5 |
| Escenario | ESC-INT-INI-007 · Estado de carga identificable · Calidad |
| Riesgo | R-08: Accesibilidad/adaptación insuficiente |
| Tipo/técnica | No funcional · Caja negra · partición de equivalencia/transición/tabla de decisión según 1.3 |
| Prioridad | Media |
| Precondiciones | 1. Ambiente de ensayo, URL/build y accesos se identifican en 2.6; no usar producción ni cuentas reales.<br>2. Restaurar el fixture indicado; perfiles/credenciales se preparan por canal seguro, nunca se guardan en archivos.<br>3. Resolver PA aplicable o registrar aceptación del supuesto provisional. |
| Datos ficticios | D-007 · Respuesta de consulta demorada en ambiente controlado; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos del caso | 1. Confirmar ambiente/perfil/fixture. 2. Mantener pendiente la respuesta y abrir Inicio. 3. Seguir el script asociado. 4. Comparar estado visible con datos ficticios. 5. Restaurar punto de control si aplica. |
| Resultado observable esperado | Se identifica el estado de carga y no aparecen datos anteriores como actuales. |
| Postcondición | No alterar datos persistentes; restaurar fixture si el caso incluye cambio controlado. |
| Evidencia prevista | Evidencia prevista: captura anonimizadas de estado visible; referencia al fixture; si aplica, respuesta autorizada o consulta de solo lectura. No hay evidencia capturada. |
| Estado real | No ejecutado; no hay resultado real. |
