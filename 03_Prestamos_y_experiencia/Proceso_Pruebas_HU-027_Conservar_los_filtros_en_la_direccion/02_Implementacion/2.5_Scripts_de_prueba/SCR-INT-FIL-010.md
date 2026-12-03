# SCR-INT-FIL-010 · Enlace filtrado del Panel abierto con un rol sin permiso

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-FIL-010.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-FIL-010 |
| Descripción | Pasos y puntos de verificación para comprobar que una persona usuaria que abre el enlace filtrado del Panel recibe Acceso denegado y no ve datos. |
| Caso asociado | INT-FIL-010 · CA-HU-027-05; RNF-002; regla 22 |
| Antes de empezar | Punto de control PC-027 restaurado. Enlace filtrado del Panel (estado = Vencido) copiado desde una sesión de S01. Sesión vigente de U01 en otro navegador. |
| Variantes | D-010. Repetir el script completo por cada variante, desde PC-027. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Con la sesión de U01, pegar el enlace filtrado del Panel y presionar Enter. | La aplicación procesa la solicitud. |
| 2 | Verificación | Leer el mensaje. | Dice Acceso denegado. |
| 3 | Verificación | Buscar préstamos o datos de U02 y E04. | No aparece ningún dato del Panel. |

**Estado final esperado:** Sesión de U01 vigente. Ningún préstamo cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente, la dirección observada y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
