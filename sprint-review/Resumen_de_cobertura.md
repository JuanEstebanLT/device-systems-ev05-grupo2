# Resumen de cobertura · EV05 · Equipo 2

**Corte:** 30 de noviembre de 2026, Colombia. **Versión:** 0.4 provisional. **Issue:** #11.

| Historia | CA previstos | Diseñados | Parciales | Sin cobertura confirmada | Pendientes de verificar | Casos / scripts únicos conocidos | Fuente |
|---|---:|---:|---:|---:|---:|---|---|
| HU-007 | 7 | 6 | 1 | 0 | 0 | 13 / 13 | [PR #14 · 4320634](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/4320634a05371c6a2df62b1ab137e5f53dde4d32/historias-de-usuario/HU-007/02_Implementacion/2.2_Matriz_de_trazabilidad.md) |
| HU-008 | 6 | 5 | 1 | 0 | 0 | 15 / 15 | [PR #24 · f5523d0](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/f5523d049c4364650a16c34c1c3ed238c794f4c0/historias-de-usuario/HU-008/02_Implementacion/2.2_Matriz_de_trazabilidad.md) |
| HU-025 | 5 | 1 | 4 | 0 | 0 | 25 / 25 | [PR #19 · 03ae8d4](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/03ae8d4da6bdaad049004f0a426bd369f82c53be/historias-de-usuario/HU-025/02_Implementacion/2.2_Matriz_de_trazabilidad.md) |
| HU-026 | 5 | 3 | 2 | 0 | 0 | 10 / 10 | [PR #15 · 27338da](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/27338dade17cc0198bb60ecd3bfd365cd0bdb61e/historias-de-usuario/HU-026/02_Implementacion/2.2_Matriz_de_trazabilidad.md) |
| HU-027 | 5 | 5 | 0 | 0 | 0 | 14 / 14 | [PR #25 · 759feaf](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/759feaf31efe88b52cb5b954810bcc3929cd1360/historias-de-usuario/HU-027/02_Implementacion/2.2_Matriz_de_trazabilidad.md) |
| HU-029 | 5 | 0 | 5 | 0 | 0 | 17 / 17 | [PR #20 · 87f98e5](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/blob/87f98e54eb0b3a78102e98c9bb1c99aaba22e6a6/historias-de-usuario/HU-029/02_Implementacion/2.2_Matriz_de_trazabilidad.md) |
| **Total** | **33** | **20** | **13** | **0** | **0** | **94 / 94** | |

- Cobertura completa propuesta: 20/33 = 60,61 %.
- Cobertura parcial: 13/33 = 39,39 %.
- Pendientes de verificar: 0/33 = 0 % (las seis matrices de autoría están disponibles).
- Asociación documental: 33/33 = 100 % (incluye parciales).
- 94 casos y 94 scripts diseñados según bancos publicados; 0 ejecuciones acreditadas.
- Cero HU aprobadas por el grupo revisor externo al corte.

Estas cifras reproducen las declaraciones de completitud de las matrices de autoría, no la validación de cada CA por un revisor. Las observaciones internas de los PR #19 y #20 siguen pendientes. HU-027 v0.2 (PR #25) recibió aprobación interna del líder mediante control asistido el 30/11; HU-008 corrigió las sugerencias de apoyo y espera revisión de Diego. Las cifras de criterios y casos no cambian. Manuela aprobó internamente HU-007 v0.5 y HU-029 con corrección CSV; su aprobación de HU-025 fue de apoyo. No se fusiona ninguna HU hasta revisión del Grupo 1.

## Vacíos y seguimiento

| Historia | Issue / PR | Acción pendiente |
|---|---|---|
| HU-007 | [#3](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/3) · [PR #14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14) | Confirmación interna v0.5 registrada; Grupo 1 pendiente. |
| HU-008 | [#4](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/4) · [PR #24](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/24) | Diego debe realizar la revisión asignada; PA-01/04 abiertas. |
| HU-025 | [#7](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/7) · [PR #19](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/19) | Ajustar oráculo obligatorio de últimos préstamos (CA-03); PA-01 a PA-03 abiertas. |
| HU-026 | [#5](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/5) · [PR #15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/15) | Confirmación de la revisión interna v0.4 pendiente; PA-01 a PA-04 abiertas. |
| HU-027 | [#6](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/6) · [PR #25](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/25) | Regla 23 ajustada y aprobada internamente; D-012A/B/C. PA-06: atributos no visibles requieren lectura autorizada; Grupo 1 pendiente. |
| HU-029 | [#8](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/8) · [PR #20](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/20) | Corregir CSV D-011; PA-01 a PA-04 abiertas. |
| Revisión cruzada | [#10](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/10) | Designación y aprobación externa por Grupo 1; revisar Grupo 3 según #21–23. |

Actualizar las cifras tras correcciones y revisiones; no cerrar #11 ni #12 hasta conciliar el corte vigente. No inventar acuerdos ni resultados.

[Volver a la matriz](Matriz_general_de_trazabilidad.md)
