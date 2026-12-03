# INT-NAV-001 · Menú de visitante

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-NAV-001.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
| --- | --- |
| Identificador | INT-NAV-001 |
| Nombre | Menú de visitante |
| Descripción | Verificar menú de visitante; riesgo: Exposición de funciones protegidas. |
| Número de orden de ejecución | 1 |
| Requerimiento asociado | RF-007 · HU-007 · CA-HU-007-01 |
| Escenario | ESC-INT-NAV-001 · Básico |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión |
| Prioridad | Alta |
| Precondición | Ambiente QA autorizado, versión y rutas registradas; punto de control restaurado; verificar el perfil y los datos indicados. Sin sesión. |
| Datos de entrada | D-001 de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-001: Inventario, historial público de equipos, Registro e Iniciar sesión disponibles; ninguna función protegida ofrecida como autorizada. |
| Postcondición | Se conserva el estado visitante. |
| Evidencia requerida | Captura del menú público y opciones disponibles. |

Cada variante se ejecutaría por separado desde su precondición; si no se cumplen las condiciones, no iniciar la corrida. No hay ejecución acreditada.
