# SCR-INT-INI-001 - Inicio público del visitante

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-001.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

Caso INT-INI-001 · HU-025 · RF-025 · CA-HU-025-01 · ESC-INT-INI-001 · Riesgo R-01: Exposición de información restringida
Antes de empezar: confirmar precondiciones, ambiente 2.6 y dato D-001; no ejecutar en producción.
Resultado esperado: Se ve el inventario real por tipo y disponibilidad; no aparecen préstamos ni resúmenes protegidos.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar la URL/build de ensayo y consultar que no sea producción. | El ambiente autorizado queda identificado; si falta, no iniciar. |
| 2 | Verificación | Restaurar el fixture y preparar el perfil indicado en el caso. | Datos coinciden con Dato asignado; no se exponen credenciales. |
| 3 | Paso | Abrir Inicio sin autenticar. | La condición del escenario queda preparada en el ambiente. |
| 4 | Paso | Abrir o recargar Inicio y esperar el estado de la consulta. | Se observa el estado real de la solicitud. |
| 5 | Verificación | Inspeccionar el bloque, permiso, mensaje o fecha que indica el caso. | El resultado observable coincide con el criterio esperado, según fixture. |
| 6 | Verificación | Comparar con el punto de control; restaurar datos si aplica y registrar solo evidencia real después de ejecutar. | El banco permanece No ejecutado hasta una corrida real. |

Al terminar una ejecución real: registrar estado, primer paso divergente e evidencia en 3.2. Actualmente no hay corrida.
