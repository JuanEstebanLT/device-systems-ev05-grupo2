# INT-NAV-011 · Navegación por teclado

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-NAV-011.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Identificador | INT-NAV-011 |
| Nombre | Navegación por teclado |
| Descripción | Verificar navegación por teclado; riesgo: Exclusión de usuarios que usan teclado. |
| Número de orden de ejecución | 11 |
| Requerimiento asociado | RF-007 · HU-007 · RNF-004 |
| Escenario | ESC-INT-NAV-011 · Calidad |
| Tipo de prueba y técnica | No funcional · Caja negra · Recorrido por teclado |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Preparar visitante sin sesión o sesión vigente de U01, S01 o A01 según D-011A/B/C/D; teclado disponible. |
| Datos de entrada | D-011A; D-011B; D-011C; D-011D de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-011A: Controles permitidos identificables, alcanzables y activables con teclado.; D-011B: Controles permitidos identificables, alcanzables y activables con teclado.; D-011C: Controles permitidos identificables, alcanzables y activables con teclado.; D-011D: Controles permitidos identificables, alcanzables y activables con teclado. |
| Postcondición | Sin modificaciones de registros; cancelar acciones de gestión. |
| Evidencia requerida | Capturas o grabación del foco y activación por perfil. |

Cada variante se ejecutaría por separado desde su precondición; si no se cumplen las condiciones, no iniciar la corrida. No hay ejecución acreditada.
