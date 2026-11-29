# SCR-INT-INI-011 - El inicio refleja cambios guardados

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-011.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado: Borrador para revisión · Ejecución: No ejecutado

Cada variante parte de F-INI-BASE restaurado y se ejecuta de forma independiente en QA desechable. Usuario Soporte ficticio. Conteo inicial de referencia: inventario portátil 3/1, tableta 2/1; activos L-001/L-003=2; vencido L-002=1; devuelto L-004=1.

| Variante/paso | Acción / verificación | Resultado esperado |
|---|---|---|
| A1 | Restaurar base; registrar préstamo nuevo L-009 para Usuario C con equipo E-001 (portátil), fecha 2026-11-26 13:00Z y vencimiento 2026-12-10 13:00Z. | Un nuevo préstamo activo; E-001 pasa disponible→no disponible. |
| A2 | Recargar Inicio y comparar. | Portátil disponible 1→0 (total 3); activos 2→3; vencidos siguen 1. |
| A3 | Restaurar F-INI-BASE y verificar antes de B. | Portátil 3/1; tableta 2/1; activos2/vencidos1. |
| B1 | Devolver L-001, asociado a E-002 portátil. | L-001 pasa activo→devuelto; E-002 queda disponible. |
| B2 | Recargar Inicio y comparar. | Portátil total3/disponibles 1→2; activos 2→1; vencidos siguen1. |
| B3 | Restaurar F-INI-BASE y verificar antes de C. | Conteos iniciales restaurados. |
| C1 | Confirmar L-003 activo en E-005 tableta (vence 2026-11-25, corte de fixture 2026-11-26); marcarlo vencido mediante la acción autorizada de Soporte. | L-003 pasa activo→vencido/no devuelto; E-005 permanece no disponible. |
| C2 | Recargar Inicio y comparar. | Activos 2→1; vencidos 1→2; tabletas total2/disponibles1 no cambian. Marcar vencido no libera equipo. |
| Final | Restaurar F-INI-BASE y comparar todos los IDs/estados iniciales. | Punto de control íntegro; si restauración falla, detener y reportar bloqueo real. |

No ejecutar si las acciones o restauración no están autorizadas. Sin corrida/evidencia actual.
