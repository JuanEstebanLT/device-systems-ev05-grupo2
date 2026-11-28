# INT-NAV-002 · Menú de usuario

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-NAV-002.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Identificador | INT-NAV-002 |
| Nombre | Menú de usuario |
| Descripción | Verificar menú de usuario; riesgo: Acceso excesivo o pérdida de funciones propias. |
| Número de orden de ejecución | 2 |
| Requerimiento asociado | RF-007 · HU-007 · CA-HU-007-02 |
| Escenario | ESC-INT-NAV-002 · Básico |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Sesión vigente de U01, rol usuario; Mis préstamos disponible para la verificación. |
| Datos de entrada | D-002 de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-002: Cuenta, consultas, solicitud de préstamo propio y Mis préstamos disponibles; sin gestión de equipos, panel detallado ni devoluciones. |
| Postcondición | Sesión de usuario permanece vigente. |
| Evidencia requerida | Captura del menú y pantalla Mis préstamos. |

Cada variante se ejecutaría por separado desde su precondición; si no se cumplen las condiciones, no iniciar la corrida. No hay ejecución acreditada.
