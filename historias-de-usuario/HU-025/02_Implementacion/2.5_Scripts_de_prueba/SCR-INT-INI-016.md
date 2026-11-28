# SCR-INT-INI-016 - Cambio de perfil en el mismo navegador

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-016.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

Caso INT-INI-016 · HU-025 · RF-025 · CA-HU-025-01; CA-HU-025-02 · ESC-INT-INI-016 · Riesgo R-02: Mezcla de préstamos/perfiles
Antes de empezar: confirmar precondiciones, ambiente 2.6 y dato D-016; no ejecutar en producción.
Resultado esperado: Bloques y datos se actualizan; no queda contenido de la sesión anterior.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar la URL/build de ensayo y consultar que no sea producción. | El ambiente autorizado queda identificado; si falta, no iniciar. |
| 2 | Verificación | Restaurar el fixture y preparar el perfil indicado en el caso. | Datos coinciden con Dato asignado; no se exponen credenciales. |
| 3 | Paso | Recorrer visitante, iniciar A, cerrar sesión e iniciar B. | La condición del escenario queda preparada en el ambiente. |
| 4 | Paso | Abrir o recargar Inicio y esperar el estado de la consulta. | Se observa el estado real de la solicitud. |
| 5 | Verificación | Inspeccionar el bloque, permiso, mensaje o fecha que indica el caso. | El resultado observable coincide con el criterio esperado, según fixture. |
| 6 | Verificación | Comparar con el punto de control; restaurar datos si aplica y registrar solo evidencia real después de ejecutar. | El banco permanece No ejecutado hasta una corrida real. |

Al terminar una ejecución real: registrar estado, primer paso divergente e evidencia en 3.2. Actualmente no hay corrida.
