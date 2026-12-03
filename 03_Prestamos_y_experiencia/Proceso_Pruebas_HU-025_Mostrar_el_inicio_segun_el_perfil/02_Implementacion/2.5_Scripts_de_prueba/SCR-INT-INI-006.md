# SCR-INT-INI-006 - Llegada al inicio después de iniciar sesión

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-006.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-006](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

Caso INT-INI-006 · HU-025/RF-025 · dato/escenario D-006

Precondición: ambiente QA autorizado y build registrada; no usar producción. F-INI-BASE; D-006; prepare cuentas ficticias de A, Soporte y Administrador.

| N.º | Tipo | Paso o verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirme ambiente no productivo, build y fixture D-006; deténgase si falta autorización/configuración. | La precondición coincide con 2.3/2.6; no se usan credenciales/datos reales. |
| 2 | Verificación | Para cada perfil, cierre la sesión anterior e inicie sesión en sesión limpia; no reutilice la sesión autenticada. | El punto de partida queda registrado para una comparación repetible. |
| 3 | Paso | Después de cada login, observe el destino y luego abra Inicio si no llegó automáticamente. | Se prepara únicamente la condición indicada para el escenario. |
| 4 | Paso | Compare bloques visibles con permisos del perfil confirmado; A no debe recibir datos personales de B ni bloques exclusivos de soporte/admin. | Cada transición corresponde al usuario recién autenticado y no conserva bloques/datos de la sesión previa. |
| 5 | Verificación | Registre observaciones y evidencia anonimizada solo después de ejecutar; compare/restaure fixture cuando aplique. | Sin corrida autorizada no se informa un resultado ni se crea evidencia. |
| 6 | Verificación | Anote paso divergente/incidencia real en 3.2 y 4.1. | Actualmente No ejecutado; incidencia no evaluable. |

No se ha ejecutado.
