# SCR-INT-ACC-015 · Mensajes de solicitud de ingreso y Acceso denegado identificables con teclado, en computador y en móvil

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-ACC-015.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-ACC-015 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que la solicitud de ingreso y Acceso denegado se identifican, se leen y permiten continuar con teclado, en computador y en teléfono móvil. |
| Caso asociado | INT-ACC-015 · RNF-004; RNF-005 |
| Antes de empezar | Punto de control PC-008 restaurado. Navegador y dispositivos acordados en 3.1 (PA-05). Para el Acceso denegado, sesión vigente de U01. |
| Variantes | D-015A, D-015B, D-015C, D-015D. Repetir el script completo por cada variante, desde PC-008. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Preparar el dispositivo y la sesión de la variante. | El dispositivo y la sesión quedan como la variante. |
| 2 | Paso | Escribir la dirección de la pantalla de la variante y presionar Enter. | Se presenta el mensaje de la variante. |
| 3 | Verificación | Leer el mensaje sin hacer zoom. | El título (solicitud de ingreso o Acceso denegado) y el texto se leen completos, sin desplazamiento horizontal. |
| 4 | Paso | Recorrer la pantalla solo con la tecla Tab. | El foco pasa por los controles para continuar y se ve dónde está. |
| 5 | Verificación | Activar con Enter el control para continuar. | El control responde con teclado. |

**Estado final esperado:** Ningún registro cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
