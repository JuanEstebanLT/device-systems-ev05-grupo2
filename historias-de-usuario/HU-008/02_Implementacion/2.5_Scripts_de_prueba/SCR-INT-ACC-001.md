# SCR-INT-ACC-001 · Solicitud de ingreso al abrir Mis préstamos sin sesión

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-ACC-001.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-ACC-001 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que, sin sesión, la pantalla Mis préstamos no muestra contenido y se solicita iniciar sesión. |
| Caso asociado | INT-ACC-001 · CA-HU-008-01 |
| Antes de empezar | Punto de control PC-008 restaurado. Navegador sin sesión iniciada (ventana privada nueva). Dirección de Mis préstamos registrada en 3.1 (PA-01). |
| Variantes | D-001. Repetir el script completo por cada variante, desde PC-008. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir una ventana privada nueva del navegador. | No hay sesión iniciada. |
| 2 | Paso | Escribir la dirección de Mis préstamos y presionar Enter. | La aplicación procesa la solicitud. |
| 3 | Verificación | Observar la pantalla que se presenta. | Se muestra la solicitud de inicio de sesión. |
| 4 | Verificación | Buscar en la pantalla préstamos, equipos o nombres de personas. | No aparece ningún dato de Mis préstamos. |

**Estado final esperado:** Sigue sin sesión. No se crea ni modifica ningún registro.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
