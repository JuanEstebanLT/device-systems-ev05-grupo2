# INT-NAV-009 · Dirección directa con rol insuficiente

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-NAV-009.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Identificador | INT-NAV-009 |
| Nombre | Dirección directa con rol insuficiente |
| Descripción | Verificar dirección directa con rol insuficiente; riesgo: Acceso indebido a pantalla protegida. |
| Número de orden de ejecución | 9 |
| Requerimiento asociado | RF-007 · HU-007 · CA-HU-007-06 |
| Escenario | ESC-INT-NAV-009 · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Sesión vigente de U01, rol usuario; E00 registrado y dirección real de edición confirmada; conservar instantánea previa y disponer de S01 o A01 para consulta autorizada en sesión separada. |
| Datos de entrada | D-009 de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-009: Acceso denegado; no se muestra pantalla de gestión ni se modifica el equipo. |
| Postcondición | E00 intacto; sesión del usuario no pierde vigencia por rechazo. |
| Evidencia requerida | Menú, dirección, rechazo y consulta de control. |

Cada variante se ejecutaría por separado desde su precondición; si no se cumplen las condiciones, no iniciar la corrida. No hay ejecución acreditada.
