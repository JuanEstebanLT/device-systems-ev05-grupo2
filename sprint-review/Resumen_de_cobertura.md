# Resumen de cobertura · EV05 · Equipo 2

**Corte:** 27 de noviembre de 2026, Colombia. **Versión:** 0.1 provisional. **Issue:** #11.

| Historia | CA previstos | Diseñados | Parciales | Sin cobertura confirmada | Pendientes de verificar | Casos / scripts únicos conocidos |
|---|---:|---:|---:|---:|---:|---|
| HU-007 | 7 | 6 | 1 | 0 | 0 | 13 / 13 |
| HU-008 | 6 | 0 | 0 | 0 | 6 | No verificado |
| HU-025 | 5 | 0 | 0 | 0 | 5 | No verificado |
| HU-026 | 5 | 3 | 2 | 0 | 0 | 10 / 10 |
| HU-027 | 5 | 0 | 0 | 0 | 5 | No verificado |
| HU-029 | 5 | 0 | 0 | 0 | 5 | No verificado |
| **Total** | **33** | **9** | **3** | **0** | **21** | **23 / 23 conocidos** |

- Cobertura completa propuesta respecto del alcance: 9/33 = 27,27 %.
- Cobertura parcial: 3/33 = 9,09 %.
- Pendientes de verificar: 21/33 = 63,64 %.
- Criterios con asociación documental conocida: 12/33 = 36,36 % (incluye parciales).
- Entre los 12 criterios con diseño publicado: 9/12 = 75 % completos propuestos; no representa al equipo completo.
- Cobertura aprobada y ejecución: no acreditadas en este corte. No calcular tasa de éxito sin resultados.

Los 23 casos incluyen recorridos de calidad y restricciones no contabilizados como CA adicionales. No sumar las apariciones repetidas de un caso en diferentes criterios. No se interpreta el 0 de las cuatro plantillas como incumplimiento definitivo.

## Vacíos y seguimiento

| Hallazgo | Issue | Responsable | Acción pendiente |
|---|---|---|---|
| CA-HU-007-06 parcial | [#3](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/3) | @JuanEstebanLT | Confirmar rutas, operación y contrato; coordinar HU-008; registrar revisión real. |
| CA-HU-026-01 y CA-HU-026-05 parciales | [#5](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/5) | @JuanEstebanLT | Confirmar esquema, metadatos y respuesta incompleta con PO; actualizar casos y matriz. |
| 6 CA de HU-008 pendientes | [#4](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/4) | @robledocordoba123-cmyk | Incorporar matriz y casos verificables. |
| 5 CA de HU-025 pendientes | [#7](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/7) | @diegobermudez098-can | Incorporar matriz y casos verificables. |
| 5 CA de HU-027 pendientes | [#6](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/6) | @robledocordoba123-cmyk | Incorporar matriz y casos verificables. |
| 5 CA de HU-029 pendientes | [#8](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/8) | @diegobermudez098-can | Incorporar matriz y casos verificables. |

## Control de actualización

- Contrastar los cambios con las matrices 2.2, casos y scripts de cada HU, y el documento original.
- Sustituir los pendientes únicamente con evidencia disponible; diferenciar diseño, revisión, aprobación y ejecución.
- Resolver o documentar vacíos con el PO, responsable y fecha real; no simular acuerdos.
- Reconciliar 33 filas, totales y porcentajes; actualizar enlaces a commits definitivos después de integración.
- Solicitar validación del equipo y revisión independiente antes de cerrar #11. La Sprint Review (#12) usará el corte validado.

[Volver a la matriz](Matriz_general_de_trazabilidad.md)

La autoinspección del autor corrige inconsistencias de precondiciones y referencias; no modifica los totales ni sustituye la revisión independiente. Consultar las versiones vigentes de los PR #14 y #15 y sus anexos de contrato lógico.
