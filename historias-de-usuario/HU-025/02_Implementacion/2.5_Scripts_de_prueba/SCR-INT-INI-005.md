# SCR-INT-INI-005 - Inicio de administrador

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-005.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-005](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

Precondición: ambiente QA autorizado y build registrada; F-INI-BASE restaurado; cuenta Administrador ficticia. CA-HU-025-03 exige que el resumen de últimos préstamos aparezca para Administración; PA-02 limita solo cantidad, orden y composición esperada.

| Paso | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirmar ambiente no productivo; restaurar E-001..E-005 y L-001..L-004. | Inventario: portátil 3/1 disponibles, tableta 2/1; activos L-001/L-003, vencido L-002, devuelto L-004. |
| 2 | Iniciar sesión como Administrador desde la pantalla de ingreso. | Se inicia la sesión de Administrador; aún no se evalúa Inicio. |
| 3 | Abrir Inicio desde la navegación del Administrador. | Inicio carga con el perfil actual. |
| 4 | Verificar inventario por tipo en Inicio. | Portátil total 3/disponible 1; tableta total 2/disponible 1. |
| 5 | Contrastar resumen de activos/vencidos con los registros. | Referencia: 2 activos (L-001, L-003), 1 vencido/no devuelto (L-002); L-004 devuelto no cuenta como vigente. |
| 6 | Verificar que el bloque de últimos préstamos aparece para Administración; anotar IDs/orden/fecha que muestra. | La presencia es obligatoria; referencia por fecha: L-003, L-001, L-004, L-002. Solo cantidad, orden y composición esperada quedan pendientes de PA-02. |
| 7 | Comprobar que no aparezcan IDs de fixture distintos ni cambien los registros tras la consulta. | Vista contrastada; E-001..E-005 y L-001..L-004 sin cambios. |

No se ha ejecutado. Registrar evidencia real en 3.2 solo tras una corrida autorizada.
