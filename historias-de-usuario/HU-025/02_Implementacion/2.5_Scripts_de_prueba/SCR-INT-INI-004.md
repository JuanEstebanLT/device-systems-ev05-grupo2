# SCR-INT-INI-004 - Inicio de soporte

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-004.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado: Borrador para revisión · Ejecución: No ejecutado

Precondición: QA no productivo, cuenta Soporte ficticia, F-INI-BASE restaurado y build identificada. Resolver PA-02 antes de juzgar completitud/cantidad/orden de «últimos préstamos».

| Paso | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirmar ambiente autorizado/build; restaurar F-INI-BASE y anotar IDs. | E-001..E-005 y L-001..L-004 coinciden con 2.3. |
| 2 | Iniciar sesión como Soporte y abrir/recargar Inicio. | Se muestra el perfil correcto. |
| 3 | Comparar inventario por tipo. | Portátil: 3 total/1 disponible; tableta: 2/1. |
| 4 | Contrastar contador/lista de activos con L-001 y L-003. | Referencia: 2 préstamos activos. Registrar formato real que ofrece la UI. |
| 5 | Contrastar vencidos con L-002 y no contar L-004 devuelto. | Referencia: 1 vencido/no devuelto; 1 devuelto excluido de vigentes. |
| 6 | Si hay bloque «últimos préstamos», anotar IDs/orden y comparar fecha: L-003 (11/20 12:00Z), L-001 (11/20 10:00Z), L-004 (11/15), L-002 (10/20). | No inventar cantidad máxima; completitud y orden se califican cuando PA-02 los defina. |
| 7 | Comparar con el punto de control y comprobar que la consulta no lo modificó. | Registros intactos. |

Sin ejecución acreditada. Evidencias se incorporan a 3.2 solo tras una corrida autorizada.
