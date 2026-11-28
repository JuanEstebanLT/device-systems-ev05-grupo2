# INT-INI-012 - Consulta de solo lectura

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-INI-012.md)

Estado del artefacto: Borrador para revisión por pares · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador y nombre | INT-INI-012 · Consulta de solo lectura |
| Requerimiento/criterio | HU-025 / RF-025 · CA-HU-025-04 |
| Escenario | ESC-INT-INI-012 · Consulta de solo lectura · Alterno |
| Riesgo | R-04: Cifras incoherentes o cambios no autorizados |
| Tipo/técnica | Funcional · Caja negra · partición de equivalencia/transición/tabla de decisión según 1.3 |
| Prioridad | Alta |
| Precondiciones | 1. Ambiente no productivo y procedimiento de respaldo/restauración aprobados.<br>2. Restaurar F-INI-BASE y registrar punto de control.<br>3. Acciones/reinicio autorizados y ventana coordinada. |
| Datos ficticios | D-012 · F-INI-BASE; copia de solo lectura de registros antes de consulta; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos del caso | 1. Confirmar ambiente/perfil/fixture. 2. Capturar el punto de control, abrir Inicio por perfil y comparar después. 3. Seguir el script asociado. 4. Comparar estado visible con datos ficticios. 5. Restaurar punto de control si aplica. |
| Resultado observable esperado | Las copias antes/después son iguales; consultar Inicio no altera registros. |
| Postcondición | No alterar datos persistentes; restaurar fixture si el caso incluye cambio controlado. |
| Evidencia prevista | Evidencia prevista: captura anonimizadas de estado visible; referencia al fixture; si aplica, respuesta autorizada o consulta de solo lectura. No hay evidencia capturada. |
| Estado real | No ejecutado; no hay resultado real. |
