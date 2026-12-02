# SCR-INT-LIS-011 - Reintento genera nueva solicitud

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-LIS-011.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-011](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-LIS-011 · HU-029/RF-029 · R-04

Precondición: ambiente no productivo, build/listado y perfil autorizados registrados en 2.6; datos ficticios de 2.3. Propuesta: Inventario HU-014 con perfil Soporte, pendiente PA-01 y confirmación de permisos. Instrumento de control y observación de solicitudes pendiente de definir y autorizar en 2.6; detener si no está disponible. No usar producción ni asumir URL, payload, códigos o mensajes no acordados.

| N.º | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirmar ambiente, build, listado, perfil e instrumento autorizado. Preparar dos respuestas consecutivas para la misma consulta: error controlado y éxito con REG-101. | Configuración registrada con ambas respuestas; si falta autorización o mecanismo, detener sin ejecutar. |
| 2 | Abrir el listado para provocar la primera respuesta de error. No pulsar Reintentar todavía. | Aviso de error y botón Reintentar visibles; no se presenta vacío exitoso ni resultado simulado. |
| 3 | Después del error y antes del clic, leer y registrar una sola vez N en el instrumento autorizado; anotar los parámetros funcionales vigentes de la consulta (filtros, búsqueda, orden o página si aplican). | N y los valores efectivos quedan registrados como línea base; no se fija una métrica de producto ni se inventan campos. |
| 4 | Pulsar Reintentar exactamente una vez; observar el contador y comparar los parámetros de la nueva solicitud con los registrados. | Contador N+1, exactamente una solicitud adicional y parámetros idénticos a los anotados antes del clic. |
| 5 | Permitir la segunda respuesta controlada exitosa y verificar el listado. | Se muestra REG-101 devuelto por la segunda respuesta; desaparece el aviso de error anterior y no se muestra vacío ni registros ajenos. |
| 6 | En una futura corrida autorizada, registrar en 3.2 los valores observados, evidencia anonimizada, paso divergente e incidencia si corresponde; actualizar 4.1 si hay defecto. | Hasta entonces No ejecutado; no hay evidencia ni resultado real. |


No ejecutado; no hay evidencia empírica.
