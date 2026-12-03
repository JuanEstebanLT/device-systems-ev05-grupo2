# INT-INI-017 - Fallo con respuesta de error

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-INI-017.md)

Estado del artefacto: Borrador para revisión por pares · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador y nombre | INT-INI-017 · Fallo con respuesta de error |
| Requerimiento/criterio | HU-025 / RF-025 · CA-HU-025-05; RF-028 |
| Escenario | ESC-INT-INI-017 · Fallo con respuesta de error · Excepción |
| Riesgo | R-05: Datos ficticios o error sin trazabilidad |
| Tipo/técnica | Funcional · Caja negra · partición de equivalencia/transición/tabla de decisión según 1.3 |
| Prioridad | Alta |
| Precondiciones | 1. Entorno controlado aprobado y contrato de respuesta confirmado.<br>2. Preparar respuesta/interrupción según 2.3; no asumir rutas, códigos o campos.<br>3. Perfil de ensayo correspondiente disponible. |
| Datos ficticios | D-017 · Respuesta controlada; identificador de fixture TEST-ERR-017; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos del caso | 1. Confirmar ambiente/perfil/fixture. 2. Configurar respuesta fallida de ensayo y abrir Inicio por perfil. 3. Seguir el script asociado. 4. Comparar estado visible con datos ficticios. 5. Restaurar punto de control si aplica. |
| Resultado observable esperado | Se comunica el error; no aparecen datos simulados, ceros ni lista vacía como éxito. |
| Postcondición | No alterar datos persistentes; restaurar fixture si el caso incluye cambio controlado. |
| Evidencia prevista | Evidencia prevista: captura anonimizadas de estado visible; referencia al fixture; si aplica, respuesta autorizada o consulta de solo lectura. No hay evidencia capturada. |
| Estado real | No ejecutado; no hay resultado real. |
