# Ensayo de Sprint Review · Equipo 2

**Preparación, no sesión realizada.** Corte 02/12/2026. Fuente: guía del instructor *Sprint Review Cliente: Diseño de Pruebas*, pp. 1–2, y GA-220501096-05, EV05 p. 22. El ensayo base dura 15 minutos; cinco minutos adicionales solo si se confirma la instrucción de Classroom. Usar el [guion vigente](Guion_Sprint_Review.md).

## Preparar las pestañas

1. [Project #8](https://github.com/users/JuanEstebanLT/projects/8) y [issue #3](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/3).
2. [Ficha descompuesta HU-007](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/01_Preparacion/1.2_Criterios_de_aceptacion.md), [matriz](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.2_Matriz_de_trazabilidad.md), [datos](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.3_Datos_de_prueba.md).
3. [Caso habitual 002](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.4_Casos_de_prueba/INT-NAV-002.md) y [script](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-NAV-002.md).
4. [Caso de excepción 009](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.4_Casos_de_prueba/INT-NAV-009.md) y [script](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-NAV-009.md).
5. [Revisión real PR #14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14), [registro 2.7](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.7_Revision_por_pares.md), [script 004 corregido](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007/02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-NAV-004.md).
6. [Resumen](Resumen_de_cobertura.md), [matriz general](Matriz_general_de_trazabilidad.md), [acta](Acta_de_Sprint_Review.md) y [retrospectiva](Retrospectiva_Sprint_1.md).

## Reparto y prueba cronometrada

| Minutos | Responsable propuesto | Qué mostrar y decir | Comprobación |
|---|---|---|---|
| 00–02 | Juan | Tablero, seis HU, 33 CA, 20 completos propuestos, 13 parciales, 94 casos y scripts. Diseño, no ejecución. | No confundir 100 % de asociación con 60,61 % completo propuesto. |
| 02–05 | Manuela | CA-HU-007-02, matriz, D-002, caso y script 002. U01 con sesión: menú, cuenta/consultas/solicitud propia/Mis préstamos; no gestión de equipos, panel detallado ni devoluciones. Abrir Mis préstamos y conservar sesión. | Mostrar los cuatro pasos y el oráculo sin simular la aplicación. |
| 05–08 | Diego | CA-HU-007-06, D-009, caso y script 009. U01, E00, instantánea previa y S01 o A01 en sesión separada. Edición no ofrecida; registrar dirección real pendiente (PA-01); Acceso denegado y formulario ausente; comprobar sesión con Mis préstamos; E00 intacto y restaurado si se ejecutó 005. | Explicar PA-01/02 y RNF-002; mencionar RNF-004/005 como recorridos complementarios. |
| 08–10 | Manuela | PR #14: cambio de SCR-INT-NAV-009, dirección registrada, rechazo observable y restauración de E00; regla 28 como antecedente. | Mostrar aprobación externa de v0.6 por Emmanuel Villa, 02/12. |
| 10–13 | Todos; Diego registra | Preguntar por situación frecuente ausente y consecuencias de un acceso indebido; clasificar aclaración, solicitud nueva o duda. | No anticipar respuesta del instructor. |
| 13–15 | Juan; Diego registra | Leer únicamente acuerdos reales, HU/CA, responsable y fecha. Explicar cómo actualizar matriz, casos y backlog. | Dejar acta y retrospectiva separadas. |

Si se confirman 20 minutos, Diego puede explicar HU-029 entre 08–13 según guion. Solo presentar el caso elegido como diseño y declarar sus preguntas abiertas; comprobar estado del PR #20 antes del ensayo.

## Recorrido de escritorio sin ayuda

Manuela sigue 002 y Diego 009 sin ayuda del autor. Cada uno explica qué dato debe preparar, acción, resultado correcto y divergencia. Si necesita adivinar, anotar el hallazgo, artefacto y ajuste antes de presentar. Para el criterio al azar, elegir uno de los 33 en la matriz y navegar desde su issue hasta el script y explicar el riesgo en una frase. Se permiten los artefactos escritos, no capturas o resultados ficticios.

| Fecha real | Revisor | CA / caso | Dato reproducible | Acción y oráculo claros | Hallazgo y ajuste / enlace |
|---|---|---|---|---|---|
| Pendiente | Manuela (propuesta) | CA-HU-007-02 / INT-NAV-002 | Por comprobar | Por comprobar | Pendiente |
| Pendiente | Diego (propuesta) | CA-HU-007-06 / INT-NAV-009 | Por comprobar | Por comprobar | Pendiente |
| Pendiente | Equipo | Criterio al azar | Por comprobar | Por comprobar | Pendiente |

No marcar la lista de verificación como completada hasta realizar el ensayo. [Preparación individual de Juan](Sustentacion_individual_Juan.md).


**Estado de integración:** Corte 02/12/2026, 22:21 COT: 6/6 HU aprobadas externamente e integradas; 33/33 criterios asociados, 20 completos propuestos y 13 parciales, 94 casos y scripts, 138 registros de datos, cero ejecuciones. Grupo 3 sin solicitudes/enlaces según el líder; registrar impedimento si persiste. Entrega 03/12/2026; confirmar hora de Classroom.
