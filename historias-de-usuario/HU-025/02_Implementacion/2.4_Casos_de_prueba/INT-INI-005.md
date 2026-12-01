# INT-INI-005 - Inicio de administrador

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-INI-005.md)

Estado del artefacto: Borrador para revisión por pares · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador y nombre | INT-INI-005 · Inicio de administrador |
| Requerimiento/criterio | HU-025 / RF-025 · CA-HU-025-03 |
| Escenario | ESC-INT-INI-005 · Inicio de administrador · Alterno |
| Riesgo | R-03: Resumen incompleto de soporte/administración |
| Tipo/técnica | Funcional · Caja negra · partición de equivalencia/transición/tabla de decisión según 1.3 |
| Prioridad | Media |
| Precondiciones | 1. Ambiente de ensayo, URL/build y accesos se identifican en 2.6; no usar producción ni cuentas reales.<br>2. Restaurar el fixture indicado; perfiles/credenciales se preparan por canal seguro, nunca se guardan en archivos.<br>3. CA-HU-025-03 exige el bloque para Administración; PA-02 deja pendientes solo cantidad, orden y composición esperada. |
| Datos ficticios | D-005 · F-INI-BASE con préstamos de Usuario A y B; ver [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Pasos del caso | 1. Confirmar ambiente/perfil/fixture. 2. Iniciar sesión como Administrador y abrir Inicio. 3. Seguir el script asociado. 4. Verificar que aparece el resumen de últimos préstamos y comparar el estado visible con los datos ficticios. 5. Restaurar punto de control si aplica. |
| Resultado observable esperado | Se muestra el resumen exigido para administrador; detalles no definidos sujetos a PA-02. |
| Postcondición | No alterar datos persistentes; restaurar fixture si el caso incluye cambio controlado. |
| Evidencia prevista | Evidencia prevista: captura anonimizadas de estado visible; referencia al fixture; si aplica, respuesta autorizada o consulta de solo lectura. No hay evidencia capturada. |
| Estado real | No ejecutado; no hay resultado real. |
