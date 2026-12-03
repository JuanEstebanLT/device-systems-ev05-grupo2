# SCR-INT-INI-023 - Fechas en español y hora local

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-023.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado: Borrador para revisión · Ejecución: No ejecutado

Precondición: QA aprobado, build/contrato registrados, fixture aislado F-INI-FECHAS cargado con tres préstamos activos de Usuario A. Anotar y restaurar la zona original del equipo. No asumir campo ni ruta de servicio.

| Paso | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Configurar zona `America/Bogota`; recargar la misma respuesta/fixture. | L-005 04:59Z → 19/11/2026 23:59; L-006 05:00Z → 20/11/2026 00:00; L-007 05:01Z → 20/11/2026 00:01. |
| 2 | Verificar fecha de cada ID de préstamo y presentación en español. | Coinciden día y minuto; valor no se desplaza ni se asigna a otro préstamo. |
| 3 | Cambiar zona a `Europe/Madrid`, recargar la misma respuesta/fixture. | L-005→20/11 05:59; L-006→20/11 06:00; L-007→20/11 06:01 (CET, UTC+01). |
| 4 | Comparar cada valor local con su instante UTC de origen. | Se conserva el instante; solo cambia su representación local. |
| 5 | Restaurar zona del equipo y fixture de QA. | Ambos se devuelven al punto de control; registrar evidencia únicamente si se ejecutó. |

No se ha ejecutado.
