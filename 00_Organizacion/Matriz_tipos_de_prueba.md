# Matriz de tipos de prueba por módulo

Fuente: GA-220501096-05, EV05, pp. 17–23; Historias de usuario de Device Systems. Corte 28/11/2026 (Colombia).

| HU | Origen propuesto | Funcional | Calidad aplicable según ficha | Técnica de caja negra | Justificación |
|---|---|---|---|---|---|
| 007 | Acceso y sesión | Menús, redirección, permisos | RNF-002/004/005 | Decisión, equivalencia, transición, límite 0/1 préstamos | Roles y estado determinan acción |
| 008 | Acceso y sesión | Ingreso, destino, acceso directo | RNF-002/004/005 | Decisión y equivalencia (propuesta) | Sesión y rol determinan respuesta |
| 025 | Préstamos y experiencia | Inicio por perfil, cifras, errores | RNF-002/003/004/005/007 | Equivalencia, decisión, cotejo de registros | Datos y perfil determinan bloques |
| 026 | Préstamos y experiencia | Diagnóstico público, fallo, metadatos | RNF-001/006/008; RNF-005 transversal | Equivalencia y cotejo de respuesta | Distinguir respuesta real y fallo, sin inventar contrato |
| 027 | Préstamos y experiencia | Persistencia de filtros y acceso | Consultar ficha pp. 56–57 y condiciones pertinentes | Transición y decisión (propuesta) | URL y permiso determinan consulta |
| 029 | Préstamos y experiencia | Carga, datos, vacío, error, retry | RNF-004/005/008 | Transición, equivalencia y cantidad 0/1/varios | Estados de respuesta observables |

Nivel previsto: integración interfaz/servicio, sistema y aceptación documental; caja blanca, pruebas unitarias sobre código, estrés, carga masiva y ejecución real fuera del alcance actual. No excluir comprobaciones específicas de calidad que exijan las fichas. Ver 1.3 de cada HU; propuesta para 008/027 no sustituye diseño de su autora.
