# INT-NAV-003 · Menú de soporte

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-NAV-003.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Identificador | INT-NAV-003 |
| Nombre | Menú de soporte |
| Descripción | Verificar menú de soporte; riesgo: Impedir trabajo de soporte o conceder eliminación. |
| Número de orden de ejecución | 3 |
| Requerimiento asociado | RF-007 · HU-007 · CA-HU-007-03 |
| Escenario | ESC-INT-NAV-003 · Básico |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Preparar sesión según cada fila de datos (visitante sin sesión). |
| Datos de entrada | D-003 de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-003: Registro y edición de equipos, gestión de préstamos, panel y devoluciones accesibles; Eliminar dispositivo no se muestra. |
| Postcondición | Sesión soporte vigente; equipo intacto. |
| Evidencia requerida | Capturas del menú, acciones del equipo y formulario. |

Cada variante se ejecutaría por separado desde su precondición; si no se cumplen las condiciones, no iniciar la corrida. No hay ejecución acreditada.
