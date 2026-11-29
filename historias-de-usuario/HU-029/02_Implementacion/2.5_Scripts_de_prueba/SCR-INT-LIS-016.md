# SCR-INT-LIS-016 - Estados y Reintentar accesibles

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-LIS-016.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-016](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-LIS-016 · HU-029/RF-029 · RNF-004 / CC-007, CC-008 · R-07

Precondición: ambiente no productivo, build/listado y perfil autorizados registrados en 2.6; lector de pantalla y teclado disponibles; respuesta demorada/error ficticias de D-016. No asumir URL, payload, código o texto no aprobado.

| N.º | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirme ambiente, build, listado, permisos y fixture D-016 antes de preparar la corrida. | Si falta una definición necesaria, detener; no usar producción. |
| 2 | Configure primero la respuesta demorada y luego el error de ensayo; deje listo un medio autorizado para detectar un retry nuevo. | Las dos transiciones están controladas; no hay texto/código de error inventado. |
| 3 | Abra el listado y, mientras la respuesta sigue pendiente, escuche el anuncio del estado de carga. | Se anuncia un estado de carga comprensible sin depender solo del color; aún no se anuncia error. |
| 4 | Entregue la respuesta de error; escuche el anuncio del error y confirme que se anuncia una vez como estado actual. | El error se distingue de carga y no quedan instrucciones contradictorias/obsoletas. |
| 5 | Sin usar el mouse, recorra con Tab hasta Reintentar; inspeccione nombre accesible y foco visible, y actívelo con Enter o Espacio según el control real. | El foco alcanza el control, su propósito se identifica y la activación por teclado es posible; se observa el nuevo estado de carga/retry. |
| 6 | Contraste la transición y la solicitud nueva con D-016 usando solo el mecanismo autorizado; registre evidencia anonimizada en una futura corrida. | El control ejecuta el retry una sola vez; sin ejecución real no se declara resultado. |
| 7 | Registre resultado/paso divergente/evidencia en 3.2 y una incidencia real en 4.1 si corresponde. | Actualmente permanece No ejecutado; la incidencia es no evaluable. |

No ejecutado; no hay evidencia empírica.
