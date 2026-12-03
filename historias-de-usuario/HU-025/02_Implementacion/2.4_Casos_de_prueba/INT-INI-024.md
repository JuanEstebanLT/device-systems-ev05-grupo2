# INT-INI-024 - Identificador de atención en aviso de error

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-INI-024.md)

Estado del artefacto: Borrador para revisión por pares · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador y nombre | INT-INI-024 · Identificador de atención en aviso de error |
| Requerimiento/criterio | HU-025 / RF-025 · RNF-008 / CC-015 transversal; RF-028 |
| Escenario | ESC-INT-INI-024 · Identificador de atención en aviso de error · Calidad |
| Riesgo | R-05: Datos ficticios o error sin trazabilidad |
| Tipo/técnica | No funcional · Caja negra · partición de equivalencia/transición/tabla de decisión según 1.3 |
| Prioridad | Alta |
| Precondiciones | 1. Entorno controlado aprobado y contrato de respuesta confirmado.<br>2. Preparar respuesta/interrupción según 2.3; no asumir rutas, códigos o campos.<br>3. Perfil de ensayo correspondiente disponible. |
| Datos ficticios | D-024 · Dos fallos: uno con TEST-ERR-024 y otro sin identificador; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos del caso | 1. Confirmar ambiente/perfil/fixture. 2. Abrir Inicio para ambas respuestas y comparar el identificador mostrado. 3. Seguir el script asociado. 4. Comparar estado visible con datos ficticios. 5. Restaurar punto de control si aplica. |
| Resultado observable esperado | Se muestra valor recibido si existe; si falta, no se inventa. |
| Postcondición | No alterar datos persistentes; restaurar fixture si el caso incluye cambio controlado. |
| Evidencia prevista | Evidencia prevista: captura anonimizadas de estado visible; referencia al fixture; si aplica, respuesta autorizada o consulta de solo lectura. No hay evidencia capturada. |
| Estado real | No ejecutado; no hay resultado real. |
