# SCR-INT-ACC-006 · Acceso denegado a una persona usuaria en Registrar dispositivo sin cambios en el inventario

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-ACC-006.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-ACC-006 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que con sesión de usuario la pantalla Registrar dispositivo responde Acceso denegado y el inventario no cambia. |
| Caso asociado | INT-ACC-006 · CA-HU-008-03 |
| Antes de empezar | Punto de control PC-008 restaurado (inventario con 3 equipos: E00, E01, E02). Sesión vigente de U01. |
| Variantes | D-006. Repetir el script completo por cada variante, desde PC-008. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir el Inventario y anotar la cantidad de equipos. | Se ven 3 equipos: E00, E01 y E02. |
| 2 | Paso | Escribir la dirección de Registrar dispositivo y presionar Enter. | La aplicación procesa la solicitud. |
| 3 | Verificación | Leer el mensaje que se presenta. | Dice Acceso denegado. |
| 4 | Verificación | Buscar campos del formulario de registro. | No se muestra el formulario. |
| 5 | Paso | Volver a abrir el Inventario. | El Inventario se muestra. |
| 6 | Verificación | Comparar la cantidad y los códigos de equipos con el paso 1. | Siguen los mismos 3 equipos; no hay equipos nuevos. |

**Estado final esperado:** Inventario con 3 equipos. Sesión de U01 vigente.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
