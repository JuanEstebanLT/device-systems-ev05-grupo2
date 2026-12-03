# INT-INI-023 - Fechas en español y hora local

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-INI-023.md) · [Datos D-023](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión por pares · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador / criterio | INT-INI-023 · HU-025 / RF-025 · RNF-007 / CC-013 |
| Escenario / riesgo | ESC-INT-INI-023 · Fechas en español y hora local · R-07 |
| Técnica / prioridad | No funcional, caja negra; valores límite alrededor de medianoche · Media |
| Precondiciones | Ambiente QA y perfiles ficticios aprobados; fixture aislado F-INI-FECHAS restaurado. El campo de fecha visible se mapea al contrato confirmado, sin asumir ruta/nombre de API. |
| Datos | D-023: L-005/E-006=04:59Z; L-006/E-007=05:00Z; L-007/E-008=05:01Z, todos activos de Usuario A. Ver tabla de conversión en 2.3. |
| Pasos | 1. Configurar zona `America/Bogota`; cargar F-INI-FECHAS. 2. Localizar por ID cada préstamo y observar su fecha. 3. Comparar L-005/006/007 con `19/11/2026 23:59`, `20/11/2026 00:00`, `20/11/2026 00:01` respectivamente. 4. Cambiar a `Europe/Madrid`; volver a cargar la misma respuesta/fixture. 5. Comparar con `20/11/2026 05:59`, `20/11/2026 06:00`, `20/11/2026 06:01`. 6. Verificar presentación en español y que no cambie el instante UTC. 7. Restaurar zona del equipo y fixture. |
| Resultado esperado | Cada fecha corresponde al mismo instante y al huso configurado; en Bogotá L-005 cae el día anterior y L-006/007 el 20/11. Madrid muestra los tres el 20/11. El formato visual exacto puede variar, pero idioma, fecha y minuto deben corresponder. |
| Postcondición / evidencia | Restaurar zona original y fixture. Evidencia solo después de ejecutar; hoy no hay evidencia ni corrida. |
| Estado real | No ejecutado. |
