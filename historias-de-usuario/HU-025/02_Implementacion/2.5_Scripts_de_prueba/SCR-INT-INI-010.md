# SCR-INT-INI-010 - Préstamos coherentes con los registros de referencia

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-INI-010.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Dato D-010](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión · Ejecución: No ejecutado

Precondición: QA autorizado, build registrada, F-INI-BASE restaurado. Probar cada perfil en sesión independiente; no mezclar resultados. PA-01 condiciona la clasificación del vencido L-002. CA-HU-025-03 exige que el resumen de últimos préstamos aparezca para Soporte y Administración; PA-02 limita solo cantidad, orden y composición.

| Paso | Acción / verificación | Resultado esperado |
|---:|---|---|
| 1 | Registrar punto de control: E-001..E-005; L-001 activo de A; L-002 vencido de A; L-003 activo de B; L-004 devuelto de A. | Inventario portátil 3/1 y tableta 2/1; estados/propietarios conocidos. |
| 2 | Iniciar sesión como Usuario A y luego abrir Inicio en su sesión. | Vista de U-A; L-003 ajeno no aparece; L-001 propio aparece; L-002 según PA-01; L-004 devuelto no se cuenta como vigente. |
| 3 | Cerrar A. Iniciar sesión como Soporte y abrir Inicio por separado. | Activos corresponden a L-001/L-003 (2); vencido a L-002 (1); L-004 excluido de vigentes. |
| 4 | Cerrar Soporte. Iniciar sesión como Administrador y abrir Inicio por separado. | Mismos registros de referencia; bloques permitidos al administrador concuerdan. |
| 5 | En Soporte y Administración verificar que «últimos préstamos» aparece; anotar IDs, orden y fechas. | El bloque debe aparecer en ambos perfiles; referencia cronológica: L-003, L-001, L-004, L-002. Solo cantidad, orden y composición esperada quedan sujetas a PA-02. |
| 6 | Comparar cada resumen mostrado contra 2.3 y registrar qué perfiles/elementos se observaron. | No se atribuyen préstamos a la persona incorrecta; los agregados observables coinciden; no se afirma completitud de PA no resueltas. |
| 7 | Comparar el fixture después de las consultas con el punto de control inicial. | E-001..E-005 y L-001..L-004 sin cambios. |

Sin ejecución. Registrar perfiles, IDs/valores observados, evidencia anonimizada y divergencia real en 3.2 solo tras autorización.
