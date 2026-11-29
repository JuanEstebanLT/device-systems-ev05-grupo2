# INT-INI-002 - Inicio de usuario con préstamos en curso

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-INI-002.md) · [Datos D-002](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión por pares · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-INI-002 |
| Criterio/RNF | HU-025 / RF-025 · CA-HU-025-02; RNF-002 / CC-003 |
| Escenario/riesgo | ESC-INT-INI-002 · Usuario con préstamos en curso · R-02: mezcla de préstamos/perfiles |
| Técnica | Funcional, caja negra; partición de equivalencia y tabla de decisión. |
| Prioridad | Alta |
| Precondiciones | QA no productivo aprobado; F-INI-BASE restaurado; sesión ficticia de Usuario A. Registrar versión/build. No iniciar si PA-01 no tiene decisión del PO para clasificar L-002 en «en curso». |
| Datos | D-002: L-001 activo y L-002 vencido de A; L-003 activo de B; L-004 devuelto de A. Totales inventario: portátil 3/1 disponibles, tableta 2/1. |
| Pasos | 1. Confirmar el fixture y la sesión U-A. 2. Abrir/recargar Inicio. 3. Comparar inventario con 3/1 y 2/1. 4. Identificar préstamos que aparecen en el bloque propio. 5. Contrastar IDs/propietarios con L-001 a L-004 en el punto de control. |
| Resultado esperado | El inventario coincide. L-001 aparece como propio activo; L-003 (ajeno) y L-004 (devuelto) no aparecen como préstamos en curso. L-002 solo se clasifica según respuesta de PA-01; no se declara cobertura completa para ese punto antes de la decisión. |
| Postcondición/evidencia | No cambia ningún registro. Evidencia prevista: captura anonimizada y comparación autorizada, solo después de ejecutar; hoy no existe evidencia. |
| Estado real | No ejecutado. |
