# INT-INI-016 - Cambio de perfil en el mismo navegador

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-INI-016.md)

Estado del artefacto: Borrador para revisión por pares · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador y nombre | INT-INI-016 · Cambio de perfil en el mismo navegador |
| Requerimiento/criterio | HU-025 / RF-025 · CA-HU-025-01; CA-HU-025-02 |
| Escenario | ESC-INT-INI-016 · Cambio de perfil en el mismo navegador · Excepción |
| Riesgo | R-02: Mezcla de préstamos/perfiles |
| Tipo/técnica | Funcional · Caja negra · partición de equivalencia/transición/tabla de decisión según 1.3 |
| Prioridad | Alta |
| Precondiciones | 1. Ambiente de ensayo, URL/build y accesos se identifican en 2.6; no usar producción ni cuentas reales.<br>2. Restaurar el fixture indicado; perfiles/credenciales se preparan por canal seguro, nunca se guardan en archivos.<br>3. Resolver PA aplicable o registrar aceptación del supuesto provisional. |
| Datos ficticios | D-016 · F-INI-BASE; mismo navegador y cierre de sesión; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos del caso | 1. Confirmar ambiente/perfil/fixture. 2. Recorrer visitante, iniciar A, cerrar sesión e iniciar B. 3. Seguir el script asociado. 4. Comparar estado visible con datos ficticios. 5. Restaurar punto de control si aplica. |
| Resultado observable esperado | Bloques y datos se actualizan; no queda contenido de la sesión anterior. |
| Postcondición | No alterar datos persistentes; restaurar fixture si el caso incluye cambio controlado. |
| Evidencia prevista | Evidencia prevista: captura anonimizadas de estado visible; referencia al fixture; si aplica, respuesta autorizada o consulta de solo lectura. No hay evidencia capturada. |
| Estado real | No ejecutado; no hay resultado real. |
