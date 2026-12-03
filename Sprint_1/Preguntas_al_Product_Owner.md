# Preguntas al Product Owner · EV05 · Equipo 2

**Corte:** 30/11/2026. Registro preparatorio; ninguna respuesta o reunión se da por realizada. Fuente: análisis 1.1 de las seis HU en los commits indicados y GA-220501096-05, EV05 pp. 20–22. Las PA de cada banco conservan su propio identificador y no se renumeran. Las propuestas de interpretación no son requisitos acordados.

## Agenda priorizada para el instructor

| ID | Prioridad propuesta | Tema | PA de origen | Pregunta agrupada | Responsable propuesto | Impacto | Respuesta |
|---|---|---|---|---|---|---|---|
| P-01 | Alta | Rutas reales y contrato de autorización | HU-007 PA-01/02; HU-008 PA-01/02/04 | ¿Qué rutas y etiquetas usar, qué pantalla inexistente sirve de control y cómo se comprueba el rechazo de una operación desde el servicio? | Juan / Manuela | CA-007-06, CA-008-05 y RNF-002 | Pendiente |
| P-02 | Alta | Contrato del servicio público | HU-026 PA-01/02; HU-025 PA-03; HU-029 PA-03 | ¿Qué campos, unidades, cabeceras e identificador ofrece el diagnóstico? ¿Qué se muestra ante respuesta incompleta, sin respuesta o fallo parcial? | Juan / Diego | CA-026-01/05; CA-025-05; CA-029-04 | Pendiente |
| P-03 | Alta | Préstamos en curso y últimos préstamos | HU-025 PA-01/02 | ¿Los vencidos no devueltos cuentan como en curso? ¿Activos/vencidos son listas o contadores? ¿Cuántos últimos, qué orden y estados? ¿El personal ve préstamos propios? | Diego | CA-025-02/03/04 | Pendiente |
| P-04 | Alta | Listados y reintento | HU-029 PA-01/02/04; HU-027 PA-01/02/03/04; HU-008 PA-03 | ¿Qué listados abarca HU-029, conserva Reintentar los filtros, y cómo se recupera una consulta tras autenticación? ¿Qué formato de parámetros, orden, búsqueda y valores inválidos se contempla? ¿Se exige independencia de listados simultáneos? | Diego / Manuela | CA-029-01 a 05; dependencias HU-027/008 | Pendiente |
| P-05 | Alta | Ambiente y verificación de integridad | HU-026 PA-03/04; HU-007 PA-02; HU-008 PA-04; HU-027 PA-06 | ¿Qué ambiente no productivo, cuentas, datos restaurables y herramientas de lectura autorizadas permiten verificar registros completos antes/después? | Equipo | Ejecución posterior; regla 23 HU-027 y RNF-002 | Pendiente |
| P-06 | Media | Accesibilidad y dispositivos | HU-007 PA-03; HU-008 PA-05; HU-027 PA-05 | ¿Qué navegador, lector de pantalla y tamaños/dispositivos se acuerdan como referencia de ensayo? | Equipo | RNF-004/005 | Pendiente |
| P-07 | Media | Estructura y presentación | Gestión EV05 | ¿Confirmamos nombres exactos de módulos de origen y duración de Sprint Review: PDF 15 min o 20 min reportados en Classroom? | Líder | Migración y ensayo | Pendiente |

Nota: HU-010 permite consulta de Usuarios a personas autenticadas; la regla 28 de HU-007 impide crear nuevas pantallas administrativas, no suprime el listado existente. HU-027 regla 21 incluye Usuarios, Inventario y Panel. No cambiar esas reglas mediante una interpretación.

## Inventario de las 25 preguntas originales

| HU / PA | Pregunta de origen | Casos afectados según banco | Responsable propuesto | Fuente | Respuesta |
|---|---|---|---|---|---|
| HU-007 / PA-01 | ¿Cuáles son las direcciones y etiquetas exactas del menú en la versión objetivo? | INT-NAV-001 a 004, 007 a 010 | Juan | [1.1 · PR #14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-007/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-007 / PA-02 | ¿Cómo se accederá al servicio de pruebas y a los datos controlados? | INT-NAV-005, 006, 013 | Juan | [1.1 · PR #14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-007/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-007 / PA-03 | ¿Qué navegadores y tamaños de pantalla se aceptarán como referencia? | INT-NAV-011, 012 | Juan | [1.1 · PR #14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-007/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-008 / PA-01 | ¿Cuáles son las direcciones reales de las pantallas protegidas (incluida Usuarios, HU-010) en la versión de QA y qué dirección inexistente se puede usar como control? | 001–006, 009–015 | Manuela | [1.1 · PR #24](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-008/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-008 / PA-02 | ¿Cómo se presenta la solicitud de ingreso: se redirige a Iniciar sesión o aparece un aviso? ¿Acceso denegado tiene un texto fijo? | 001–005, 009, 011, 013, 015 | Manuela | [1.1 · PR #24](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-008/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-008 / PA-03 | ¿El destino se conserva si el ingreso falla una o más veces antes de acertar, o si se cierra el navegador? | 003, 004, 011 | Manuela | [1.1 · PR #24](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-008/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-008 / PA-04 | ¿Cuál es el contrato de la operación de registro de dispositivo en el servicio y cómo se accede al servicio de QA? | 014 | Manuela | [1.1 · PR #24](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-008/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-008 / PA-05 | ¿Qué navegador y qué dispositivos (computador y teléfono) se acuerdan para RNF-004 y RNF-005? | 015 | Manuela | [1.1 · PR #24](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-008/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-025 / PA-01 | ¿«Préstamos en curso» son los activos y los vencidos que todavía no se devolvieron? | INT-INI-002, 003, 010, 015 | Diego | [1.1 · PR #19](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-025/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-025 / PA-02 | En soporte y administración: ¿los préstamos activos y vencidos son contadores, listas o ambos? ¿Qué son los «últimos préstamos» (cuántos, en qué orden y de qué estados)? ¿Ven también sus propios préstamos en curso? | INT-INI-004, 005, 010, 011 | Diego | [1.1 · PR #19](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-025/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-025 / PA-03 | Si falla solo una de las consultas (por ejemplo, el inventario carga y los préstamos no), ¿se muestra lo cargado y el error de la otra, o un error general? ¿El aviso de error incluye el identificador de atención? | INT-INI-017, 018, 019, 024 | Diego | [1.1 · PR #19](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-025/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-026 / PA-01 | ¿Cuál es la dirección y el contrato de diagnóstico (campos, cabeceras, valores válidos, unidades)? | INT-SER-001, 003, 004, 006, 007, 010 | Juan | [1.1 · PR #15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-026/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-026 / PA-02 | ¿Qué presentación debe usarse para respuestas incompletas y datos previos tras un fallo? | INT-SER-004, 005, 010 | Juan | [1.1 · PR #15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-026/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-026 / PA-03 | ¿Qué ambiente, cuentas de prueba y dispositivos están disponibles? | Todos | Juan | [1.1 · PR #15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-026/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-026 / PA-04 | ¿Cómo se acredita que la consulta no modifica registros? | INT-SER-009 | Juan | [1.1 · PR #15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-026/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-027 / PA-01 | ¿Cómo se representan los filtros en la dirección (nombres y formato de los parámetros)? | 001–008, 013, 014 | Manuela | [1.1 · PR #25](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-027/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-027 / PA-02 | ¿El orden del listado de Usuarios y el texto de búsqueda del Inventario también se conservan en la dirección? | 003, 005 | Manuela | [1.1 · PR #25](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-027/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-027 / PA-03 | ¿Qué debe pasar si la dirección trae un valor de filtro que no existe (por ejemplo, un estado inventado)? | — | Manuela | [1.1 · PR #25](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-027/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-027 / PA-04 | Si un visitante abre el enlace filtrado de un listado protegido e inicia sesión con permiso, ¿se conservan los filtros del enlace? | 009, 011 | Manuela | [1.1 · PR #25](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-027/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-027 / PA-05 | ¿Qué navegador y qué dispositivos (computador y teléfono) se acuerdan para RNF-004 y RNF-005? | 013, 014 | Manuela | [1.1 · PR #25](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-027/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-027 / PA-06 | ¿Los listados muestran todos los atributos que se comparan (rol y estado de las cuentas; tipo, marca, serie y disponibilidad de los equipos; persona, equipo y estado de los préstamos), o hay una consulta de lectura autorizada para QA? | 012 | Manuela | [1.1 · PR #25](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-027/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-029 / PA-01 | ¿Qué pantallas/listados están incluidos? | Todos | Diego | [1.1 · PR #20](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-029/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-029 / PA-02 | ¿Reintentar conserva consulta y filtros vigentes? | 007-011 | Diego | [1.1 · PR #20](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-029/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-029 / PA-03 | ¿Qué identificador presenta el aviso? | 005, 006, 014, 015 | Diego | [1.1 · PR #20](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-029/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |
| HU-029 / PA-04 | Si hay varios listados simultáneos, ¿sus estados son independientes? | Extensión opcional | Diego | [1.1 · PR #20](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/main/historias-de-usuario/HU-029/01_Preparacion/1.1_Analisis_de_la_HU.md) | Pendiente |

## Registro de decisiones reales

| Fecha | Pregunta | Respuesta textual o referencia del PO | Decisión (aclaración / cambio / pendiente) | Responsable | Artefacto/PR afectado | Fecha objetivo |
|---|---|---|---|---|---|---|
| Pendiente | — | — | — | — | — | — |

Después de recibir respuesta, el autor actualiza 1.1, caso/dato/script, matriz 2.2 e informe si corresponde; el líder recalcula la matriz general #17 y guion #18. No convertir una duda de ambiente en resultado de ejecución. [Acta](Acta_de_refinamiento.md).


**Corte 02/12:** enlaces a bancos publicados vigentes; las preguntas continúan abiertas hasta respuesta real. No se presume que el PO haya aprobado contratos o rutas.


**Seguimiento final:** Grupo 1 aprobó los seis diseños. HU-026: Jhon mantiene PA-02 como observación no bloqueante; concretar resultado observable por campo omitido en INT-SER-010 y SCR-INT-SER-010 cuando PO responda. No se altera el alcance ni se cierran preguntas sin evidencia.
