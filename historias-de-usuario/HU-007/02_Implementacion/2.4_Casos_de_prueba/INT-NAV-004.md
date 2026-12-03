# INT-NAV-004 · Menú de administrador

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-NAV-004.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Identificador | INT-NAV-004 |
| Nombre | Menú de administrador |
| Descripción | Verificar menú de administrador; riesgo: Privilegios de administrador incorrectos o pantallas administrativas de usuarios fuera del alcance. |
| Número de orden de ejecución | 4 |
| Requerimiento asociado | RF-007 · HU-007 · CA-HU-007-04 · regla 28 (p. 15) |
| Escenario | ESC-INT-NAV-004 · Básico |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Sesión vigente de A01, rol administrador; E00 registrado. |
| Datos de entrada | D-004 de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-004: Funciones de soporte y Eliminar dispositivo disponibles; no se incorporan pantallas administrativas web para gestionar usuarios (listar, crear, editar o eliminar) a partir de capacidades del servicio. La consulta autorizada de usuarios y el perfil propio no se confunden con esas pantallas nuevas. |
| Postcondición | No se ejecuta eliminación; equipo intacto. |
| Evidencia requerida | Capturas del menú, acciones del equipo y revisión de navegación administrativa visible; constancia de ausencia de pantallas adicionales. |

Cada variante se ejecutaría por separado desde su precondición; si no se cumplen las condiciones, no iniciar la corrida. No hay ejecución acreditada.
