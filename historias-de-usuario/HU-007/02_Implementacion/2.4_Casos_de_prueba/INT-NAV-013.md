# INT-NAV-013 · Operación protegida sin permiso

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-NAV-013.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Identificador | INT-NAV-013 |
| Nombre | Operación protegida sin permiso |
| Descripción | Verificar operación protegida sin permiso; riesgo: Eliminación no autorizada desde servicio. |
| Número de orden de ejecución | 13 |
| Requerimiento asociado | RF-007 · HU-007 · CA-HU-007-06; RNF-002 |
| Escenario | ESC-INT-NAV-013 · Excepción |
| Tipo de prueba y técnica | Funcional y no funcional · Caja negra · Partición de equivalencia |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Sesión vigente de S01, rol soporte; E00 sin préstamos; operación protegida documentada y autorizada exclusivamente en QA; conservar instantánea previa y cuenta de control A01 en sesión separada. Confirmar permiso de uso de datos descartables y disponibilidad de restauración. |
| Datos de entrada | D-013 de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-013: Solicitud rechazada por rol; E00 y sus registros permanecen. |
| Postcondición | E00 intacto; no se usan servicios reales ni credenciales ajenas. |
| Evidencia requerida | Respuesta de servicio sin tokens y consulta previa/posterior. |

Cada variante se ejecutaría por separado desde su precondición; si no se cumplen las condiciones, no iniciar la corrida. No hay ejecución acreditada.
