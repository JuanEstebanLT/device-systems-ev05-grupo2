# SCR-INT-FIL-009 · Enlace filtrado del Panel abierto sin sesión

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-FIL-009.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-FIL-009 |
| Descripción | Pasos y puntos de verificación para comprobar que un visitante que abre el enlace filtrado del Panel no ve datos y se le pide iniciar sesión. |
| Caso asociado | INT-FIL-009 · CA-HU-027-05; RNF-002 |
| Antes de empezar | Punto de control PC-027 restaurado. Enlace filtrado del Panel (estado = Activo) copiado desde una sesión de S01. Navegador sin sesión (ventana privada). |
| Variantes | D-009. Repetir el script completo por cada variante, desde PC-027. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir una ventana privada nueva. | No hay sesión. |
| 2 | Paso | Pegar el enlace filtrado del Panel y presionar Enter. | La aplicación procesa la solicitud. |
| 3 | Verificación | Observar la pantalla. | Se muestra la solicitud de inicio de sesión. |
| 4 | Verificación | Buscar préstamos, contadores, nombres o correos. | No aparece ningún dato del Panel. |

**Estado final esperado:** Sigue sin sesión. Ningún préstamo cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente, la dirección observada y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
