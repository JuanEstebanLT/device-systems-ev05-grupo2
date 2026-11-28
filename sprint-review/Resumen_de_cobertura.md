# Resumen de cobertura · EV05 · Equipo 2

**Corte:** 28 de noviembre de 2026, Colombia. **Versión:** 0.2 provisional. **Issue:** #11.

| Historia | CA previstos | Diseñados | Parciales | Sin cobertura confirmada | Pendientes de verificar | Casos / scripts únicos conocidos |
|---|---:|---:|---:|---:|---:|---|
| HU-007 | 7 | 6 | 1 | 0 | 0 | 13 / 13 |
| HU-008 | 6 | 0 | 0 | 0 | 6 | No verificado |
| HU-025 | 5 | 5 | 0 | 0 | 0 | 25 / 25 |
| HU-026 | 5 | 3 | 2 | 0 | 0 | 10 / 10 |
| HU-027 | 5 | 0 | 0 | 0 | 5 | No verificado |
| HU-029 | 5 | 5 | 0 | 0 | 0 | 17 / 17 |
| **Total** | **33** | **19** | **3** | **0** | **11** | **65 / 65 conocidos** |

- Cobertura completa propuesta: 19/33 = 57,58 %.
- Cobertura parcial: 3/33 = 9,09 %.
- Pendientes de verificar: 11/33 = 33,33 %.
- Asociación documental: 22/33 = 66,67 % (incluye parciales).
- Sin cobertura confirmada: 0 (no equivale a afirmar que todas las HU están cubiertas).
- 65 casos y scripts según bancos publicados; 0 ejecuciones acreditadas.

HU-025 y HU-029 declaran 5/5 completos provisionales cada una; no se consideran aprobadas. HU-007 atendió las observaciones internas de Manuela; HU-026 tiene aprobación histórica de Diego sobre v0.3. La matriz no acredita aprobación externa ni aceptación del producto.

## Vacíos y seguimiento

| Hallazgo | Issue | Acción pendiente |
|---|---|---|
| CA-HU-007-06 parcial | [#3](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/3) | Confirmar rutas y contrato; coordinar HU-008; confirmar ajuste de revisión de regla 28. |
| CA-HU-026-01 y 05 parciales | [#5](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/5) | Confirmar campos, metadatos, respuesta incompleta y PA-03/04 antes de ejecutar. |
| HU-025 publicada | [#7](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/7) | Revisión interna del líder y revisión cruzada externa. |
| HU-029 publicada | [#8](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/8) | Revisión interna de Manuela y revisión cruzada externa. |
| HU-008, HU-027 | [#4](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/4), [#6](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/6) | Incorporar matrices y casos cuando estén publicados. |
| Revisión cruzada | [#1](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/1), [#10](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/10) | Confirmar guía del 19/11, acceso y revisores designados del Grupo 1. |

## Control de actualización

Actualizar a commits definitivos después de ajustes y revisiones; reconciliar las 33 filas y porcentajes. Diferenciar diseño, revisión, aprobación y ejecución. Registrar vacíos y decisiones reales. Validar con el equipo antes de cerrar #11 y actualizar #12.

[Volver a la matriz](Matriz_general_de_trazabilidad.md)
