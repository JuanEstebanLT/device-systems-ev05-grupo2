# INT-INI-010 - Préstamos coherentes con los registros de referencia

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-INI-010.md)

Estado del artefacto: Borrador para revisión por pares · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador y nombre | INT-INI-010 · Préstamos coherentes con los registros de referencia |
| Requerimiento/criterio | HU-025 / RF-025 · CA-HU-025-02; CA-HU-025-03; CA-HU-025-04 |
| Escenario | ESC-INT-INI-010 · Préstamos coherentes con los registros de referencia · Alterno |
| Riesgo | R-04: Cifras incoherentes o cambios no autorizados |
| Tipo/técnica | Funcional · Caja negra · partición de equivalencia/transición/tabla de decisión según 1.3 |
| Prioridad | Alta |
| Precondiciones | 1. Ambiente de ensayo, URL/build y accesos se identifican en 2.6; no usar producción ni cuentas reales.<br>2. Restaurar el fixture indicado; perfiles/credenciales se preparan por canal seguro, nunca se guardan en archivos.<br>3. Resolver PA aplicable o registrar aceptación del supuesto provisional. |
| Datos ficticios | D-010 · F-INI-BASE; L-001 activo, L-002 vencido, L-003 activo, L-004 devuelto; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos del caso | 1. Confirmar ambiente/perfil/fixture. 2. Confirmar que el resumen de últimos préstamos aparece para Soporte y Administración; anotar IDs/estados observables. 3. Comparar los bloques visibles con el estado de cada préstamo en el punto de control. 4. Seguir el script asociado. 4. Comparar estado visible con datos ficticios. 5. Restaurar punto de control si aplica. |
| Resultado observable esperado | En Soporte y Administración aparece el bloque de últimos préstamos (CA-HU-025-03). Los préstamos visibles corresponden al perfil y a los registros; PA-02 deja pendientes solo cantidad, orden y composición esperada. |
| Postcondición | No alterar datos persistentes; restaurar fixture si el caso incluye cambio controlado. |
| Evidencia prevista | Evidencia prevista: captura anonimizadas de estado visible; referencia al fixture; si aplica, respuesta autorizada o consulta de solo lectura. No hay evidencia capturada. |
| Estado real | No ejecutado; no hay resultado real. |
