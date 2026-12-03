# Mapa de riesgos QA

Fuente: GA-220501096-05, EV05, pp. 17–23; Historias de usuario de Device Systems. Corte 02/12/2026 (Colombia).

Evaluación cualitativa propuesta: impacto y probabilidad B=1, M=2, A=3; prioridad alta si producto ≥6, media 3–4, baja 1–2. La probabilidad es una estimación de diseño, no frecuencia observada.

| ID | Riesgo | HU afectadas | Impacto | Probabilidad | Prioridad | Tratamiento | Responsable |
|---|---|---|---|---|---|---|---|
| RQ-01 | Acceso o acción no autorizada | 007,008,025,027,029 | A | A | Alta | Tabla de decisión por rol/sesión; comprobar acceso directo y registros sin cambios | Autores |
| RQ-02 | Pérdida de historial por eliminación | 007 | A | M | Alta | 0/1 préstamos; estados activo, vencido, devuelto | Juan |
| RQ-03 | Resumen incoherente o préstamos ajenos | 025 | A | M | Alta | Comparar con dataset y perfil | Diego |
| RQ-04 | Datos secretos o diagnóstico falso | 026 | A | M | Alta | Respuestas controladas, límites, ID y errores | Juan |
| RQ-05 | Filtros perdidos o URL concede permisos | 027 | A | M | Alta | Recarga, apertura, Atrás, roles | Manuela |
| RQ-06 | Confundir carga, vacío y error; retry ficticio | 029 | A | M | Alta | Estados y nueva solicitud | Diego |
| RQ-07 | Interfaz inaccesible o datos cortados | 007,008,025,026,027,029 | M | M | Media | Teclado y tamaños propuestos según RNF pertinentes | Autores |
| RG-01 | Contratos y ambiente no confirmados | 007,026; demás según banco | A | A | Alta | Registrar PA; no inventar rutas ni resultados | Líder / PO |
| RG-02 | Capacidad numérica sin confirmar; seis bancos publicados | Transversal | A | A | Alta | Disponibilidad operativa reportada; cuantificar si se confirma y ajustar cierre | Equipo |
| RG-03 | Revisión cruzada y permisos sin confirmar | Todas | A | A | Alta | Grupo 1 en revisión; Grupo 3 sin solicitud/enlaces, comunicar al instructor si persiste; no simular revisión | Líder |
| RG-04 | Migración rompe enlaces o PR | Todas | A | M | Alta | Migración coordinada, conservar autoría, validar enlaces | Líder |

Revisar en Daily y antes de cierre. No se han observado defectos del producto.


**Corte final 02/12:** RG de revisión entrante mitigado: seis aprobaciones externas y merges. Permanece riesgo por revisión saliente (Grupo 3 sin solicitud/enlace), acceso del instructor y PA abiertas; registrar impedimento y no marcar revisión realizada. Migración y verificación de enlaces en cierre.
