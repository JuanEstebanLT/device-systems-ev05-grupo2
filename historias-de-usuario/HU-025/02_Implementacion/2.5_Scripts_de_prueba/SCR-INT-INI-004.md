# SCR-INT-INI-004 - Inicio de soporte

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-004.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado: Borrador para revisión · Ejecución: No ejecutado

Precondición: QA no productivo, cuenta Soporte ficticia, F-INI-BASE restaurado y build identificada. CA-HU-025-03 exige que el resumen de últimos préstamos aparezca para Soporte. PA-02 deja pendientes solo cantidad, orden y composición esperada.

| Paso | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirmar ambiente autorizado/build; restaurar F-INI-BASE y anotar IDs. | E-001..E-005 y L-001..L-004 coinciden con 2.3. |
| 2 | Iniciar sesión como Soporte desde la pantalla de ingreso. | La sesión de soporte se inicia; aún no se evalúa el resumen. |
| 3 | Abrir Inicio desde la navegación disponible para Soporte. | Se carga el Inicio del perfil Soporte. |
| 4 | Comparar inventario por tipo. | Portátil: 3 total/1 disponible; tableta: 2/1. |
| 5 | Contrastar contador/lista de activos con L-001 y L-003. | Referencia: 2 préstamos activos. Registrar el formato visible. |
| 6 | Contrastar vencidos con L-002 y no contar L-004 devuelto. | Referencia: 1 vencido/no devuelto; L-004 excluido de vigentes. |
| 7 | Verificar que «últimos préstamos» aparece para Soporte; anotar IDs/orden y contrastar fechas: L-003 (20/11 12:00Z), L-001 (20/11 10:00Z), L-004 (15/11), L-002 (20/10). | La presencia es obligatoria; solo cantidad, orden y composición se califican cuando PA-02 los defina. |
| 8 | Comparar con el punto de control y comprobar que la consulta no lo modificó. | Registros intactos. |

Sin ejecución acreditada. Evidencias se incorporan a 3.2 solo tras una corrida autorizada.
