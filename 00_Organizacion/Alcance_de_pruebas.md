# Alcance de pruebas

Fuente: GA-220501096-05, EV05, pp. 17–23; Historias de usuario de Device Systems. Corte 28/11/2026 (Colombia).

**Objetivo:** diseñar pruebas trazables de las seis HU, con riesgo, CA, escenario, caso, datos ficticios y script reproducible; revisar con Grupo 1 y presentar al cliente. El compromiso del Sprint depende de capacidad real y DoR, no de asignación por sí sola.

| HU | Superficie incluida | Límite |
|---|---|---|
| 007 | Menú público y autenticado, acciones según rol, autorización protegida | No agregar pantallas administrativas de usuarios |
| 008 | Pantallas protegidas, sesión, destino, autorización | Consultas públicas permanecen públicas |
| 025 | Inicio público y bloques protegidos por perfil; inventario y préstamos | No simular cifras ni alterar registros |
| 026 | Bloque público de información del servicio, lectura y metadatos | No exigir sesión ni exponer secretos |
| 027 | Filtros y URL de Usuarios, Inventario, panel de préstamos | URL no concede permisos |
| 029 | Listados públicos/restringidos, estado y reintento | No confundir vacío con fallo ni alterar datos |

Fuera de alcance: desarrollar aplicación, ejecutar contra producción, automatizar sin ambiente, alterar otras HU o añadir requisitos sin PO. Conservar 03 y 04 en No ejecutado. Dependencias se usan para diseñar oráculos, no para apropiarse del banco de otro grupo.

[DoR](DoR.md) · [DoD](DoD.md) · [Matriz](Matriz_asignacion_HU.md).
