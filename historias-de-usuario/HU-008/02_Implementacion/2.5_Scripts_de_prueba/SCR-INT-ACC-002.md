# SCR-INT-ACC-002 · Solicitud de ingreso al abrir el Panel de préstamos sin sesión

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-ACC-002.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-ACC-002 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que, sin sesión, la pantalla del Panel de préstamos pide iniciar sesión y no responde con Acceso denegado. |
| Caso asociado | INT-ACC-002 · CA-HU-008-01; regla 27 |
| Antes de empezar | Punto de control PC-008 restaurado. Navegador sin sesión iniciada. Dirección del Panel de préstamos registrada en 3.1 (PA-01). |
| Variantes | D-002. Repetir el script completo por cada variante, desde PC-008. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir una ventana privada nueva del navegador. | No hay sesión iniciada. |
| 2 | Paso | Escribir la dirección del Panel de préstamos y presionar Enter. | La aplicación procesa la solicitud. |
| 3 | Verificación | Leer el mensaje o la pantalla que se presenta. | Es la solicitud de inicio de sesión; no dice Acceso denegado. |
| 4 | Verificación | Buscar contadores, préstamos o nombres de personas. | No aparece ningún dato del panel. |

**Estado final esperado:** Sigue sin sesión. El préstamo P01 y los equipos E00–E02 no cambian.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
