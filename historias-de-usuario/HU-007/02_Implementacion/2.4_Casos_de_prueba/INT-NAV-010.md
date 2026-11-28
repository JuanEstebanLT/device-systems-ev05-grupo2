# INT-NAV-010 · Menú tras cerrar sesión

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-NAV-010.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Identificador | INT-NAV-010 |
| Nombre | Menú tras cerrar sesión |
| Descripción | Verificar menú tras cerrar sesión; riesgo: Persistencia indebida del menú autenticado. |
| Número de orden de ejecución | 10 |
| Requerimiento asociado | RF-007 · HU-007 · CA-HU-007-07 |
| Escenario | ESC-INT-NAV-010 · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · Transición de estados |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Sesión vigente de U01, S01 o A01 según D-010A/B/C antes del cierre. |
| Datos de entrada | D-010A; D-010B; D-010C de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-010A: Menú visitante; no se conserva acceso a funciones protegidas.; D-010B: Menú visitante; no se conserva acceso a funciones protegidas.; D-010C: Menú visitante; no se conserva acceso a funciones protegidas. |
| Postcondición | Estado visitante. |
| Evidencia requerida | Menú antes/después, solicitud de ingreso. |

Cada variante se ejecutaría por separado desde su precondición; si no se cumplen las condiciones, no iniciar la corrida. No hay ejecución acreditada.
