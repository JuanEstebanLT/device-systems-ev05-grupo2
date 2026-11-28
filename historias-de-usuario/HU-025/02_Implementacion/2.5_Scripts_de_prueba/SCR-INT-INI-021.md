# SCR-INT-INI-021 - Uso con lector de pantalla

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-021.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

Caso INT-INI-021 · HU-025 · RF-025 · RNF-004 / CC-008 · ESC-INT-INI-021 · Riesgo R-08: Accesibilidad/adaptación insuficiente
Antes de empezar: confirmar precondiciones, ambiente 2.6 y dato D-021; no ejecutar en producción.
Resultado esperado: Lector identifica bloques y anuncia estados de carga y avisos.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar la URL/build de ensayo y consultar que no sea producción. | El ambiente autorizado queda identificado; si falta, no iniciar. |
| 2 | Verificación | Restaurar el fixture y preparar el perfil indicado en el caso. | Datos coinciden con Dato asignado; no se exponen credenciales. |
| 3 | Paso | Recorrer Inicio con lector en cada estado preparado. | La condición del escenario queda preparada en el ambiente. |
| 4 | Paso | Recorrer Inicio con lector en cada estado preparado. | Se completa el recorrido de calidad indicado. |
| 5 | Verificación | Inspeccionar el bloque, permiso, mensaje o fecha que indica el caso. | El resultado observable coincide con el criterio esperado, según fixture. |
| 6 | Verificación | Comparar con el punto de control; restaurar datos si aplica y registrar solo evidencia real después de ejecutar. | El banco permanece No ejecutado hasta una corrida real. |

Al terminar una ejecución real: registrar estado, primer paso divergente e evidencia en 3.2. Actualmente no hay corrida.
