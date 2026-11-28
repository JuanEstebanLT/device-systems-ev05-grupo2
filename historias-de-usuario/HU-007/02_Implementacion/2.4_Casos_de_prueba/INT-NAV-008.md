# INT-NAV-008 · Iniciar sesión con sesión vigente

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-NAV-008.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Identificador | INT-NAV-008 |
| Nombre | Iniciar sesión con sesión vigente |
| Descripción | Verificar iniciar sesión con sesión vigente; riesgo: Formulario de ingreso accesible con sesión. |
| Número de orden de ejecución | 8 |
| Requerimiento asociado | RF-007 · HU-007 · CA-HU-007-05 |
| Escenario | ESC-INT-NAV-008 · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Transición de estados |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Sesión vigente de U01, S01 o A01 según D-008A/B/C; aislar cada perfil. |
| Datos de entrada | D-008A; D-008B; D-008C de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-008A: Redirige a Inicio sin presentar formulario de Iniciar sesión.; D-008B: Redirige a Inicio sin presentar formulario de Iniciar sesión.; D-008C: Redirige a Inicio sin presentar formulario de Iniciar sesión. |
| Postcondición | Sesión vigente. |
| Evidencia requerida | Capturas de dirección solicitada y pantalla final. |

Cada variante se ejecutaría por separado desde su precondición; si no se cumplen las condiciones, no iniciar la corrida. No hay ejecución acreditada.
