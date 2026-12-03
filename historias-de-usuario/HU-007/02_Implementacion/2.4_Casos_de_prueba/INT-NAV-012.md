# INT-NAV-012 · Navegación en computador y móvil

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-NAV-012.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Identificador | INT-NAV-012 |
| Nombre | Navegación en computador y móvil |
| Descripción | Verificar navegación en computador y móvil; riesgo: Acciones permitidas ocultas por diseño. |
| Número de orden de ejecución | 12 |
| Requerimiento asociado | RF-007 · HU-007 · RNF-005 |
| Escenario | ESC-INT-NAV-012 · Calidad |
| Tipo de prueba y técnica | No funcional · Caja negra · Comparación de configuraciones |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Preparar visitante sin sesión o sesión vigente de U01, S01 o A01 según D-012A a H; configurar dimensión de la variante. |
| Datos de entrada | D-012A; D-012B; D-012C; D-012D; D-012E; D-012F; D-012G; D-012H de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-012A: Opciones permitidas localizables, legibles y utilizables; no se pierden por diseño.; D-012B: Opciones permitidas localizables, legibles y utilizables; no se pierden por diseño.; D-012C: Opciones permitidas localizables, legibles y utilizables; no se pierden por diseño.; D-012D: Opciones permitidas localizables, legibles y utilizables; no se pierden por diseño.; D-012E: Opciones permitidas localizables, legibles y utilizables; no se pierden por diseño.; D-012F: Opciones permitidas localizables, legibles y utilizables; no se pierden por diseño.; D-012G: Opciones permitidas localizables, legibles y utilizables; no se pierden por diseño.; D-012H: Opciones permitidas localizables, legibles y utilizables; no se pierden por diseño. |
| Postcondición | Datos sin cambios. Repetir por perfil y dimensión. |
| Evidencia requerida | Capturas por perfil y dimensión; anotar dispositivo/navegador. |

Cada variante se ejecutaría por separado desde su precondición; si no se cumplen las condiciones, no iniciar la corrida. No hay ejecución acreditada.
