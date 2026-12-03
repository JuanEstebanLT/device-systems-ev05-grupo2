# INT-INI-019 - Falla una sola consulta del inicio

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-INI-019.md)

Estado del artefacto: Borrador para revisión por pares · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador y nombre | INT-INI-019 · Falla una sola consulta del inicio |
| Requerimiento/criterio | HU-025 / RF-025 · CA-HU-025-05 |
| Escenario | ESC-INT-INI-019 · Falla una sola consulta del inicio · Excepción |
| Riesgo | R-06: Confusión entre vacío y error |
| Tipo/técnica | Funcional · Caja negra · partición de equivalencia/transición/tabla de decisión según 1.3 |
| Prioridad | Media |
| Precondiciones | 1. Entorno controlado aprobado y contrato de respuesta confirmado.<br>2. Preparar respuesta/interrupción según 2.3; no asumir rutas, códigos o campos.<br>3. Perfil de ensayo correspondiente disponible. |
| Datos ficticios | D-019 · Inventario responde con F-INI-BASE; consulta de préstamos falla; PA-03; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos del caso | 1. Confirmar ambiente/perfil/fixture. 2. Configurar fallo parcial autorizado y abrir Inicio. 3. Seguir el script asociado. 4. Comparar estado visible con datos ficticios. 5. Restaurar punto de control si aplica. |
| Resultado observable esperado | Bloque fallido informa error sin datos simulados; presentación del bloque restante según PA-03. |
| Postcondición | No alterar datos persistentes; restaurar fixture si el caso incluye cambio controlado. |
| Evidencia prevista | Evidencia prevista: captura anonimizadas de estado visible; referencia al fixture; si aplica, respuesta autorizada o consulta de solo lectura. No hay evidencia capturada. |
| Estado real | No ejecutado; no hay resultado real. |
