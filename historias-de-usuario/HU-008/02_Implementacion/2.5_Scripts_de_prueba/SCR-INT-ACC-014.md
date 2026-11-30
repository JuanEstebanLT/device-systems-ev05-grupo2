# SCR-INT-ACC-014 · Operación protegida rechazada en el servicio sin cambios en los registros

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-ACC-014.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-ACC-014 |
| Descripción | Pasos y puntos de verificación para comprobar que si una persona usuaria solicita al servicio el registro de un dispositivo, la operación se rechaza y ni el inventario ni el préstamo P01 cambian. |
| Caso asociado | INT-ACC-014 · RNF-002; CA-HU-008-03 |
| Antes de empezar | Punto de control PC-008 restaurado. Sesión vigente de U01. Sesión de la cuenta de control S01 en otra ventana. Contrato de la operación de registro y acceso al servicio de QA confirmados (PA-04). Si no se confirman, al ejecutar el caso se registra como Bloqueado; hoy está No ejecutado. |
| Variantes | D-014. Repetir el script completo por cada variante, desde PC-008. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Consultar el Inventario y anotar de cada equipo el código, el tipo, el nombre y la disponibilidad. | E00 portátil «QA-E00» disponible; E01 tableta «QA-E01» prestada; E02 monitor «QA-E02» disponible. |
| 2 | Paso | Con la cuenta de control S01, abrir P01 en el Panel de préstamos y anotar el usuario, el equipo y el estado. | P01: U01, E01, activo. |
| 3 | Paso | Con la sesión de U01, enviar al servicio de QA la operación de registro con los datos de E03 (según PA-04). | El servicio responde. |
| 4 | Verificación | Revisar la respuesta. | La operación se rechaza por falta de permiso; no confirma un registro. |
| 5 | Paso | Volver a consultar el Inventario. | Se muestra el inventario. |
| 6 | Verificación | Buscar E03. | E03 no existe; siguen solo E00, E01 y E02. |
| 7 | Verificación | Comparar el tipo, el nombre y la disponibilidad de E00, E01 y E02 con el paso 1. | Ningún atributo cambió. |
| 8 | Paso | Con S01, volver a abrir P01. | Se muestra P01. |
| 9 | Verificación | Comparar el usuario, el equipo y el estado de P01 con el paso 2. | P01 sigue siendo de U01, con E01 y activo. Si algún atributo no se muestra, se anota como no comprobado; no se da por igual solo porque los códigos coinciden. |

**Estado final esperado:** Inventario y préstamos iguales a PC-008 (mismos registros y mismos atributos). Sesión de U01 vigente.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
