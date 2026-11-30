# SCR-INT-ACC-014 · Operación protegida rechazada en el servicio sin cambios en los registros

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-ACC-014.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-ACC-014 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que si una persona usuaria solicita al servicio el registro de un dispositivo, la operación se rechaza y el inventario no cambia. |
| Caso asociado | INT-ACC-014 · RNF-002; CA-HU-008-03 |
| Antes de empezar | Punto de control PC-008 restaurado. Sesión vigente de U01. Contrato de la operación de registro y acceso al servicio de QA confirmados (PA-04). Si no se confirman, el caso queda Bloqueado. |
| Variantes | D-014. Repetir el script completo por cada variante, desde PC-008. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Consultar el Inventario y anotar los equipos. | Se ven E00, E01 y E02. |
| 2 | Paso | Con la sesión de U01, enviar al servicio de QA la operación de registro con los datos de E03 (según PA-04). | El servicio responde. |
| 3 | Verificación | Revisar la respuesta. | La operación se rechaza por falta de permiso; no confirma un registro. |
| 4 | Paso | Volver a consultar el Inventario. | Se muestra el inventario. |
| 5 | Verificación | Buscar E03. | E03 no existe; siguen solo E00, E01 y E02. |

**Estado final esperado:** Inventario con 3 equipos. Sesión de U01 vigente.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
