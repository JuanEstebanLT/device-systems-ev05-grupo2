# SCR-INT-INI-017 - Fallo con respuesta de error

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-017.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-017](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

Caso INT-INI-017 · HU-025/RF-025 · dato/escenario D-017

Precondición: ambiente QA autorizado y build registrada; no usar producción. Perfil indicado en D-017; fixture de error con identificador ficticio TEST-ERR-017; preparar respuesta antes de abrir Inicio.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirme ambiente no productivo, build y fixture D-017; deténgase si falta autorización/configuración. | La precondición coincide con 2.3/2.6; no se usan credenciales/datos reales. |
| 2 | Verificación | Abra Inicio e inicie la consulta que recibirá la respuesta de error preparada. | El punto de partida queda registrado para una comparación repetible. |
| 3 | Paso | Observe aviso/bloque fallido y contraste únicamente el ID entregado por el fixture. | Se prepara únicamente la condición indicada para el escenario. |
| 4 | Paso | Confirme que no se muestran ceros, filas ficticias ni vacío exitoso para ocultar el error. No exigir campos/código/texto no definidos. | El fallo se identifica como error; si se presenta identificador, es exactamente TEST-ERR-017; no hay dato simulado. |
| 5 | Verificación | Registre observaciones y evidencia anonimizada solo después de ejecutar; compare/restaure fixture cuando aplique. | Sin corrida autorizada no se informa un resultado ni se crea evidencia. |
| 6 | Verificación | Anote paso divergente/incidencia real en 3.2 y 4.1. | Actualmente No ejecutado; incidencia no evaluable. |

No se ha ejecutado.
