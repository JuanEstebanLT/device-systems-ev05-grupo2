# SCR-INT-INI-002 - Inicio de usuario con préstamos en curso

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-002.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado: Borrador para revisión · Ejecución: No ejecutado

Precondición: QA no productivo aprobado; F-INI-BASE restaurado; Usuario A ficticio; registrar build. PA-01 requiere respuesta antes de concluir sobre L-002. No usar producción.

| Paso | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirmar que ambiente/build son los autorizados y no corresponden a producción. | Si no se confirma, detener sin iniciar corrida. |
| 2 | Cargar F-INI-BASE. Comprobar E-001..E-005, L-001..L-004 y punto de referencia. | Portátil 3 total/1 disponible; tableta 2/1; no se cambian datos. |
| 3 | Iniciar sesión como Usuario A y abrir Inicio. | Perfil actual identificado como U-A; sin datos de la sesión anterior. |
| 4 | Comparar inventario mostrado. | Coincide exactamente con portátil 3/1 y tableta 2/1. |
| 5 | Revisar préstamos propios e IDs/propietarios según D-002. | L-001 activo de A aparece; L-003 de B no; L-004 devuelto no aparece como vigente. |
| 6 | Comparar L-002 (vencido/no devuelto) con respuesta documentada de PA-01. | Incluir/excluir únicamente según acuerdo del PO; si no hay respuesta, dejar este oráculo pendiente y no aprobar cobertura completa. |
| 7 | Verificar que no aparezcan resúmenes exclusivos de soporte/admin y que no haya cambios en el fixture. | Sin bloque restringido ni alteración de registros. |

No se ha ejecutado este script. Tras una corrida real, registrar resultado/evidencia en 3.2.
