# INT-INI-014 - Usuario sin acceso a resúmenes de soporte

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-INI-014.md) · [Datos D-014](../2.3_Datos_de_prueba.md#datos-por-caso)

Estado del artefacto: Borrador para revisión por pares · Ejecución: No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-INI-014 |
| Criterio/RNF | HU-025 / RF-025 · CA-HU-025-02/03; RNF-002 / CC-003 |
| Escenario/riesgo | ESC-INT-INI-014 · Usuario no autorizado · R-01: exposición de información restringida |
| Técnica | Funcional, caja negra; tabla de decisión/permisos y comparación de datos. |
| Prioridad | Alta |
| Precondiciones | QA no productivo; F-INI-BASE; cuenta de Usuario A; contrato de consultas confirmado antes de probar una respuesta del servicio. No inventar rutas/códigos. |
| Datos | D-014: U-A tiene L-001/L-002; L-003 pertenece a B; resúmenes de personal se derivan de L-001..L-004. |
| Pasos | 1. Iniciar sesión como U-A y abrir Inicio. 2. Verificar por separado qué bloques aparecen en la interfaz. 3. Confirmar que no se muestran contadores/listas de activos, vencidos o últimos préstamos exclusivos de Soporte/Administrador. 4. Contrastar préstamos propios con D-014: L-003 y sus datos de B no deben exponerse; L-002 sigue sujeto a PA-01. 5. Si el contrato permite una solicitud protegida directa, ejecutar únicamente el método/ruta documentados en QA y comprobar rechazo conforme al contrato; si no existe operación directa definida, no inventarla ni inferir seguridad del solo hecho de ocultar un bloque. 6. Comparar registros antes/después. |
| Resultado esperado | La interfaz de Usuario A no expone resúmenes de personal ni datos ajenos. Cualquier rechazo de servicio se contrasta con el contrato real; PA-01 y contrato pendientes limitan la completitud. No se altera F-INI-BASE. |
| Postcondición/evidencia | Registros intactos. Evidencia prevista: pantalla y, solo si hay contrato autorizado, respuesta sin tokens/secretos. No hay evidencia capturada. |
| Estado real | No ejecutado. |
