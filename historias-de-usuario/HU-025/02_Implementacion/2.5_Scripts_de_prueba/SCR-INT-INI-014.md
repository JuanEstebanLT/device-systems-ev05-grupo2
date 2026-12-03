# SCR-INT-INI-014 - Usuario sin acceso a resúmenes de soporte

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-014.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

Estado: Borrador para revisión · Ejecución: No ejecutado

Precondición: QA autorizado, F-INI-BASE y Usuario A; conocer contrato de las consultas si se verificará respuesta de servicio. No inferir seguridad a partir de la ocultación de un bloque ni inventar una ruta.

| Paso | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Confirmar ambiente/build; restaurar E-001..E-005 y L-001..L-004. | Punto de control conocido; 2 activos, 1 vencido, 1 devuelto. |
| 2 | Iniciar sesión como Usuario A. | La sesión U-A se inicia; aún no se evalúan los bloques. |
| 3 | Abrir Inicio desde la navegación disponible para U-A. | Se carga Inicio para el perfil U-A. |
| 4 | Inspeccionar los bloques de UI disponibles. | No aparecen paneles/listas exclusivos de soporte/admin (activos globales, vencidos globales o últimos préstamos globales). |
| 5 | Contrastar datos propios. | No aparece L-003 de Usuario B ni resumen global. L-001 se reconoce propio; L-002 queda según PA-01. |
| 6 | Solo si contrato aprobado define una operación protegida directa, solicitarla conforme al contrato desde QA autorizado. | Servicio rechaza por rol conforme al contrato y conserva registros; sin contrato/ruta, omitir y registrar pendiente. |
| 7 | Comparar inventario/préstamos antes y después. | E-001..E-005 y L-001..L-004 sin cambios. |

Capturar pantalla anonimizada; respuesta autorizada sin tokens/secretos. No hay ejecución ni evidencia real.
