# SCR-INT-INI-018 - Fallo de conexión sin respuesta

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-018.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-018](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

Caso INT-INI-018 · HU-025/RF-025 · dato/escenario D-018

Precondición: ambiente QA autorizado y build registrada; no usar producción. D-018; prepare interrupción controlada sin respuesta y anote los datos visibles antes de la consulta.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirme ambiente no productivo, build y fixture D-018; deténgase si falta autorización/configuración. | La precondición coincide con 2.3/2.6; no se usan credenciales/datos reales. |
| 2 | Verificación | Abra Inicio e inicie la consulta que será interrumpida. | El punto de partida queda registrado para una comparación repetible. |
| 3 | Paso | Observe el estado final sin atribuir código ni ID a una respuesta inexistente. | Se prepara únicamente la condición indicada para el escenario. |
| 4 | Paso | Compruebe que contenido anterior no se etiqueta como resultado actual ni se convierte en éxito vacío. | Se comunica fallo/no respuesta según diseño; no se inventa identificador y no se presenta dato obsoleto como actual. |
| 5 | Verificación | Registre observaciones y evidencia anonimizada solo después de ejecutar; compare/restaure fixture cuando aplique. | Sin corrida autorizada no se informa un resultado ni se crea evidencia. |
| 6 | Verificación | Anote paso divergente/incidencia real en 3.2 y 4.1. | Actualmente No ejecutado; incidencia no evaluable. |

No se ha ejecutado.
