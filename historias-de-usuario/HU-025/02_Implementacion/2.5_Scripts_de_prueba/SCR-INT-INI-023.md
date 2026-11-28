# SCR-INT-INI-023 - Fechas en español y hora local

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-023.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

Caso INT-INI-023 · HU-025 · RF-025 · RNF-007 / CC-013 · ESC-INT-INI-023 · Riesgo R-07: Fecha local incorrecta
Antes de empezar: confirmar precondiciones, ambiente 2.6 y dato D-023; no ejecutar en producción.
Resultado esperado: Fechas en español/hora local y representan los mismos instantes UTC.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar la URL/build de ensayo y consultar que no sea producción. | El ambiente autorizado queda identificado; si falta, no iniciar. |
| 2 | Verificación | Restaurar el fixture y preparar el perfil indicado en el caso. | Datos coinciden con Dato asignado; no se exponen credenciales. |
| 3 | Paso | Mostrar préstamos con instantes y cambiar zona local de prueba. | La condición del escenario queda preparada en el ambiente. |
| 4 | Paso | Mostrar préstamos con instantes y cambiar zona local de prueba. | Se completa el recorrido de calidad indicado. |
| 5 | Verificación | Inspeccionar el bloque, permiso, mensaje o fecha que indica el caso. | El resultado observable coincide con el criterio esperado, según fixture. |
| 6 | Verificación | Comparar con el punto de control; restaurar datos si aplica y registrar solo evidencia real después de ejecutar. | El banco permanece No ejecutado hasta una corrida real. |

Al terminar una ejecución real: registrar estado, primer paso divergente e evidencia en 3.2. Actualmente no hay corrida.
