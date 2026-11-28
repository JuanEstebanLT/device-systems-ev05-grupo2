# SCR-INT-INI-014 - Usuario sin acceso a resúmenes de soporte

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-014.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

Caso INT-INI-014 · HU-025 · RF-025 · CA-HU-025-02; CA-HU-025-03; RNF-002 / CC-003 · ESC-INT-INI-014 · Riesgo R-01: Exposición de información restringida
Antes de empezar: confirmar precondiciones, ambiente 2.6 y dato D-014; no ejecutar en producción.
Resultado esperado: Usuario no obtiene resúmenes exclusivos; rechazo según contrato y registros sin cambio.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar la URL/build de ensayo y consultar que no sea producción. | El ambiente autorizado queda identificado; si falta, no iniciar. |
| 2 | Verificación | Restaurar el fixture y preparar el perfil indicado en el caso. | Datos coinciden con Dato asignado; no se exponen credenciales. |
| 3 | Paso | Iniciar sesión como Usuario A y comprobar rechazo de resumen protegido. | La condición del escenario queda preparada en el ambiente. |
| 4 | Paso | Abrir o recargar Inicio y esperar el estado de la consulta. | Se observa el estado real de la solicitud. |
| 5 | Verificación | Inspeccionar respuesta/aviso con herramientas autorizadas y contrato confirmado. | Permiso/error/ID recibido observable; no se infiere una ruta. |
| 6 | Verificación | Comparar con el punto de control; restaurar datos si aplica y registrar solo evidencia real después de ejecutar. | El banco permanece No ejecutado hasta una corrida real. |

Al terminar una ejecución real: registrar estado, primer paso divergente e evidencia en 3.2. Actualmente no hay corrida.
