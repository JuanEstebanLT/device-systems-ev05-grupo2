# INT-INI-013 - Visitante sin acceso a información restringida

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-INI-013.md)

Estado del artefacto: Borrador para revisión por pares · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador y nombre | INT-INI-013 · Visitante sin acceso a información restringida |
| Requerimiento/criterio | HU-025 / RF-025 · CA-HU-025-01; RNF-002 / CC-003 |
| Escenario | ESC-INT-INI-013 · Visitante sin acceso a información restringida · Excepción |
| Riesgo | R-01: Exposición de información restringida |
| Tipo/técnica | Funcional · Caja negra · partición de equivalencia/transición/tabla de decisión según 1.3 |
| Prioridad | Alta |
| Precondiciones | 1. Ambiente de ensayo, URL/build y accesos se identifican en 2.6; no usar producción ni cuentas reales.<br>2. Restaurar el fixture indicado; perfiles/credenciales se preparan por canal seguro, nunca se guardan en archivos.<br>3. Resolver PA aplicable o registrar aceptación del supuesto provisional. |
| Datos ficticios | D-013 · F-INI-BASE; inspección de pantalla/respuestas autorizada, sin ruta supuesta; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos del caso | 1. Confirmar ambiente/perfil/fixture. 2. Abrir Inicio y comprobar que no se entregue información protegida. 3. Seguir el script asociado. 4. Comparar estado visible con datos ficticios. 5. Restaurar punto de control si aplica. |
| Resultado observable esperado | La pantalla y la respuesta permitida no exponen préstamos/resúmenes protegidos; registros sin cambio. |
| Postcondición | No alterar datos persistentes; restaurar fixture si el caso incluye cambio controlado. |
| Evidencia prevista | Evidencia prevista: captura anonimizadas de estado visible; referencia al fixture; si aplica, respuesta autorizada o consulta de solo lectura. No hay evidencia capturada. |
| Estado real | No ejecutado; no hay resultado real. |
