# SCR-INT-LIS-013 - Reintento conserva controles de acceso

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-LIS-013.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-013](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado
Caso INT-LIS-013 · HU-029/RF-029 · R-05

Precondición: ambiente no productivo, build/listado y perfil autorizados registrados en 2.6; datos ficticios de 2.3. No usar producción ni asumir URL, payload, códigos o mensajes no acordados.

| N.º | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirme ambiente, build, listado, permisos y fixture D-013 antes de preparar la corrida. | Si falta una definición necesaria, detener; ninguna prueba se ejecuta en producción. |
| 2 | Confirme primero con PO/equipo que el listado es protegido y cuáles son los perfiles autorizados/no autorizados; use D-013 en sesiones aisladas. | La condición inicial corresponde a D-013; registre el estado de partida sin alterar datos ajenos al ensayo. |
| 3 | En la sesión autorizada inicie consulta, obtenga error y pulse Reintentar; luego pruebe en sesión separada del perfil sin permiso solo si está aprobado. | Se realiza únicamente la transición prevista para INT-LIS-013. |
| 4 | Compare respuestas/vista y registros expuestos por perfil; verifique que el retry no hereda privilegios ni revela datos a la sesión no autorizada. | Permisos iguales antes/después del retry; el perfil sin permiso no ve datos protegidos. Si la protección/perfiles no se confirman, detener y dejar bloqueado por PA-01/02. |
| 5 | Compare con la respuesta/fixture y punto de control aplicables; anote evidencia anonimizada solo durante una futura corrida autorizada. | No se declara resultado real antes de ejecutar. |
| 6 | Registre en 3.2 resultado, paso divergente, evidencia e incidencia observada; actualice 4.1 si aparece defecto. | Hasta la corrida, estado No ejecutado e incidencia no evaluable. |

No ejecutado; no hay evidencia empírica.

PA-01/PA-02 abiertas: no ejecutar la comparación de autorización hasta confirmar el listado protegido y los perfiles. No inventar códigos, rutas, contratos ni contenido del mensaje.
