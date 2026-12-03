# SCR-INT-FIL-011 · Enlace filtrado de Usuarios abierto sin sesión

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-FIL-011.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-FIL-011 |
| Descripción | Pasos y puntos de verificación para comprobar que un visitante que abre un enlace filtrado del listado de Usuarios no ve cuentas y se le pide iniciar sesión. |
| Caso asociado | INT-FIL-011 · CA-HU-027-05; RNF-002; regla 22 |
| Antes de empezar | Punto de control PC-027 restaurado. Enlace filtrado de Usuarios (rol = usuario, estado = activo) copiado desde una sesión de U01. Navegador sin sesión. |
| Variantes | D-011. Repetir el script completo por cada variante, desde PC-027. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir una ventana privada nueva. | No hay sesión. |
| 2 | Paso | Pegar el enlace filtrado de Usuarios y presionar Enter. | La aplicación procesa la solicitud. |
| 3 | Verificación | Observar la pantalla. | Se muestra la solicitud de inicio de sesión. |
| 4 | Verificación | Buscar nombres o correos de cuentas. | No aparece ninguna cuenta. |

**Estado final esperado:** Sigue sin sesión. Ninguna cuenta cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente, la dirección observada y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
