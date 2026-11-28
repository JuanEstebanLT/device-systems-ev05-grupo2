# SCR-INT-INI-017 - Fallo con respuesta de error

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-017.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

Caso INT-INI-017 · HU-025 · RF-025 · CA-HU-025-05; RF-028 · ESC-INT-INI-017 · Riesgo R-05: Datos ficticios o error sin trazabilidad
Antes de empezar: confirmar precondiciones, ambiente 2.6 y dato D-017; no ejecutar en producción.
Resultado esperado: Se comunica el error; no aparecen datos simulados, ceros ni lista vacía como éxito.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar la URL/build de ensayo y consultar que no sea producción. | El ambiente autorizado queda identificado; si falta, no iniciar. |
| 2 | Verificación | Restaurar el fixture y preparar el perfil indicado en el caso. | Datos coinciden con Dato asignado; no se exponen credenciales. |
| 3 | Paso | Configurar respuesta fallida de ensayo y abrir Inicio por perfil. | La condición del escenario queda preparada en el ambiente. |
| 4 | Paso | Abrir o recargar Inicio y esperar el estado de la consulta. | Se observa el estado real de la solicitud. |
| 5 | Verificación | Inspeccionar respuesta/aviso con herramientas autorizadas y contrato confirmado. | Permiso/error/ID recibido observable; no se infiere una ruta. |
| 6 | Verificación | Comparar con el punto de control; restaurar datos si aplica y registrar solo evidencia real después de ejecutar. | El banco permanece No ejecutado hasta una corrida real. |

Al terminar una ejecución real: registrar estado, primer paso divergente e evidencia en 3.2. Actualmente no hay corrida.
