# INT-INI-018 - Fallo de conexión sin respuesta

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-INI-018.md)

Estado del artefacto: Borrador para revisión por pares · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador y nombre | INT-INI-018 · Fallo de conexión sin respuesta |
| Requerimiento/criterio | HU-025 / RF-025 · CA-HU-025-05; RF-028 |
| Escenario | ESC-INT-INI-018 · Fallo de conexión sin respuesta · Excepción |
| Riesgo | R-05: Datos ficticios o error sin trazabilidad |
| Tipo/técnica | Funcional · Caja negra · partición de equivalencia/transición/tabla de decisión según 1.3 |
| Prioridad | Alta |
| Precondiciones | 1. Entorno controlado aprobado y contrato de respuesta confirmado.<br>2. Preparar respuesta/interrupción según 2.3; no asumir rutas, códigos o campos.<br>3. Perfil de ensayo correspondiente disponible. |
| Datos ficticios | D-018 · Interrupción controlada sin respuesta; F-INI-BASE solo para comparar; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos del caso | 1. Confirmar ambiente/perfil/fixture. 2. Interrumpir la consulta en ensayo y abrir Inicio. 3. Seguir el script asociado. 4. Comparar estado visible con datos ficticios. 5. Restaurar punto de control si aplica. |
| Resultado observable esperado | Se comunica fallo; datos anteriores no se presentan como actuales ni como éxito. |
| Postcondición | No alterar datos persistentes; restaurar fixture si el caso incluye cambio controlado. |
| Evidencia prevista | Evidencia prevista: captura anonimizadas de estado visible; referencia al fixture; si aplica, respuesta autorizada o consulta de solo lectura. No hay evidencia capturada. |
| Estado real | No ejecutado; no hay resultado real. |
