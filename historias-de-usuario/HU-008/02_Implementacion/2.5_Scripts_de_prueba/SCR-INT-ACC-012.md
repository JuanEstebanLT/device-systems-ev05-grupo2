# SCR-INT-ACC-012 · Consultas públicas sin solicitud de ingreso

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INT-ACC-012.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-ACC-012 |
| Descripción | Pasos y puntos de verificación para comprobar: verificar que un visitante abre el Inventario y el historial de un dispositivo sin que se le pida iniciar sesión. |
| Caso asociado | INT-ACC-012 · Regla 25 |
| Antes de empezar | Punto de control PC-008 restaurado. Navegador sin sesión. |
| Variantes | D-012A, D-012B. Repetir el script completo por cada variante, desde PC-008. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Sin sesión, abrir la pantalla pública de la variante. | La aplicación procesa la solicitud. |
| 2 | Verificación | Observar la pantalla. | Se muestra la consulta pública; no se pide iniciar sesión. |
| 3 | Verificación | Revisar el contenido. | D-012A: E00, E01 y E02. D-012B: historial de E01 con P01. |

**Estado final esperado:** Sigue sin sesión. Ningún registro cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Por ahora: **No ejecutado**.
