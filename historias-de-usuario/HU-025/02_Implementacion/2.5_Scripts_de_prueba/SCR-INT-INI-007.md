# SCR-INT-INI-007 - Estado de carga identificable

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-007.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-007](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

Caso INT-INI-007 · HU-025/RF-025 · dato/escenario D-007

Precondición: ambiente QA autorizado y build registrada; no usar producción. Visitante; D-007; configure respuesta demorada y registre el contenido previo visible antes de la consulta.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirme ambiente no productivo, build y fixture D-007; deténgase si falta autorización/configuración. | La precondición coincide con 2.3/2.6; no se usan credenciales/datos reales. |
| 2 | Verificación | Abra Inicio mientras la respuesta sigue pendiente. | El punto de partida queda registrado para una comparación repetible. |
| 3 | Paso | Observe el indicador/aviso de carga y cualquier bloque previo sin entregar aún la respuesta. | Se prepara únicamente la condición indicada para el escenario. |
| 4 | Paso | Compruebe que carga se identifica y contenido anterior no se presenta como resultado actual. | Carga identificable; ningún dato obsoleto se representa como actual. |
| 5 | Verificación | Registre observaciones y evidencia anonimizada solo después de ejecutar; compare/restaure fixture cuando aplique. | Sin corrida autorizada no se informa un resultado ni se crea evidencia. |
| 6 | Verificación | Anote paso divergente/incidencia real en 3.2 y 4.1. | Actualmente No ejecutado; incidencia no evaluable. |

No se ha ejecutado.
