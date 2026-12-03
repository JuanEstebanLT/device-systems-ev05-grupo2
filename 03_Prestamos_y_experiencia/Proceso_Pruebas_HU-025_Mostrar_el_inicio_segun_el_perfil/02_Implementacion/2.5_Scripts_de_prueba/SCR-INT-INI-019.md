# SCR-INT-INI-019 - Falla una sola consulta del inicio

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-019.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-019](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

Caso INT-INI-019 · HU-025/RF-025 · dato/escenario D-019

Precondición: ambiente QA autorizado y build registrada; no usar producción. Soporte; F-INI-BASE; D-019; deje inventario exitoso y falle solo la consulta de préstamos en fixture controlada.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirme ambiente no productivo, build y fixture D-019; deténgase si falta autorización/configuración. | La precondición coincide con 2.3/2.6; no se usan credenciales/datos reales. |
| 2 | Verificación | Inicie sesión como Soporte y abra Inicio en sesión limpia. | El punto de partida queda registrado para una comparación repetible. |
| 3 | Paso | Observe por separado el resultado del bloque de inventario y el error del bloque de préstamos. | Se prepara únicamente la condición indicada para el escenario. |
| 4 | Paso | Compare inventario con 3/1 portátil y 2/1 tableta; para préstamos, registre el error sin simular valores. Tratamiento del bloque exitoso queda sujeto a PA-03. | El fallo parcial se distingue del éxito de inventario; no se marca completo el oráculo de preservación hasta resolver PA-03. |
| 5 | Verificación | Registre observaciones y evidencia anonimizada solo después de ejecutar; compare/restaure fixture cuando aplique. | Sin corrida autorizada no se informa un resultado ni se crea evidencia. |
| 6 | Verificación | Anote paso divergente/incidencia real en 3.2 y 4.1. | Actualmente No ejecutado; incidencia no evaluable. |

No se ha ejecutado.
