# SCR-INT-LIS-016 - Estados y Reintentar accesibles

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-LIS-016.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-LIS-016 · HU-029/RF-029 · RNF-004 / CC-007, CC-008 · ESC-INT-LIS-016 · Riesgo R-07: Estado o control inaccesible/no usable
Antes de empezar: confirmar precondiciones y fixture D-016; nunca usar producción ni rutas no documentadas.
Resultado esperado: Estado/aviso se anuncia; control tiene nombre, foco visible y se activa por teclado.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar ambiente, build, listado y permisos registrados en 2.6. | Si dato requerido falta, detener; no iniciar en producción. |
| 2 | Verificación | Restaurar la fixture indicada en 2.3 y disponer la respuesta controlada. | La condición coincide con Dato del caso y no usa valores reales. |
| 3 | Paso | Recorrer carga, error y control Reintentar con teclado y lector. | Se prepara la solicitud/respuesta indicada sin inferir contrato. |
| 4 | Paso | Recorrer carga, error y control Reintentar con teclado y lector. | Se realiza recorrido con la configuración de accesibilidad/pantalla indicada. |
| 5 | Verificación | Inspeccionar datos, vacío, error, identificador o accesibilidad según el caso. | El resultado observable coincide con CA/RNF asociado. |
| 6 | Verificación | Comparar con la fixture y registrar evidencia únicamente después de una futura ejecución real. | Por ahora el caso continúa No ejecutado. |

Al ejecutar en una corrida real: registrar resultado, paso divergente y evidencia en 3.2. No hay corrida actualmente.
