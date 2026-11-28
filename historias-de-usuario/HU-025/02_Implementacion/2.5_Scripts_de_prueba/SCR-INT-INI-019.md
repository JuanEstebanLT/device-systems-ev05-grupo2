# SCR-INT-INI-019 - Falla una sola consulta del inicio

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-019.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

Caso INT-INI-019 · HU-025 · RF-025 · CA-HU-025-05 · ESC-INT-INI-019 · Riesgo R-06: Confusión entre vacío y error
Antes de empezar: confirmar precondiciones, ambiente 2.6 y dato D-019; no ejecutar en producción.
Resultado esperado: Bloque fallido informa error sin datos simulados; presentación del bloque restante según PA-03.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar la URL/build de ensayo y consultar que no sea producción. | El ambiente autorizado queda identificado; si falta, no iniciar. |
| 2 | Verificación | Restaurar el fixture y preparar el perfil indicado en el caso. | Datos coinciden con Dato asignado; no se exponen credenciales. |
| 3 | Paso | Configurar fallo parcial autorizado y abrir Inicio. | La condición del escenario queda preparada en el ambiente. |
| 4 | Paso | Abrir o recargar Inicio y esperar el estado de la consulta. | Se observa el estado real de la solicitud. |
| 5 | Verificación | Inspeccionar respuesta/aviso con herramientas autorizadas y contrato confirmado. | Permiso/error/ID recibido observable; no se infiere una ruta. |
| 6 | Verificación | Comparar con el punto de control; restaurar datos si aplica y registrar solo evidencia real después de ejecutar. | El banco permanece No ejecutado hasta una corrida real. |

Al terminar una ejecución real: registrar estado, primer paso divergente e evidencia en 3.2. Actualmente no hay corrida.
