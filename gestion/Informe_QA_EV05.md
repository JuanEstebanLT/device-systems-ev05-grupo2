# Informe transversal de calidad documental · EV05 · Equipo 2

Corte 02/12/2026. Control de apoyo a #10 (responsable Manuela); preparado por líder con asistencia, pendiente de validación de la responsable. Fuente GA-220501096-05 EV05 pp. 19–22. No es informe de ejecución.

| HU | Archivos base | Casos | Scripts | Registros CSV | CA completos propuestos | CA parciales |
|---|---:|---:|---:|---:|---:|---:|
| 007 | 21/21 | 13 | 13 | 31 | 6 | 1 |
| 008 | 21/21 | 15 | 15 | 25 | 5 | 1 |
| 025 | 21/21 | 25 | 25 | 25 | 1 | 4 |
| 026 | 21/21 | 10 | 10 | 19 | 3 | 2 |
| 027 | 21/21 | 14 | 14 | 21 | 5 | 0 |
| 029 | 21/21 | 17 | 17 | 17 | 0 | 5 |
| Total | 126/126 | 94 | 94 | 138 | 20 | 13 |

Control estructural del corte: archivos base disponibles, correspondencia por identificador caso/script, 138 filas CSV con número de columnas correcto, matrices con 33 CA asociados, informes 4.2 sin resultados de ejecución. No equivale a inspección exhaustiva de todos los pasos ni identidad semántica de todos los CSV. Los 13 parciales conservan preguntas abiertas; no afirmar 100% de cobertura completa.

| HU | PR | Banco vigente al corte | Revisor externo registrado | Estado |
|---|---|---|---|---|
| HU-007 | [#14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14) | [78c4831](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/78c483179d6b4d581f980f7baff43079dd91d816/historias-de-usuario/HU-007) | @EmmanuelVilla12 | Aprobada externamente (v0.6); merge pendiente |
| HU-008 | [#24](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/24) | [46df7cd](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/46df7cd2ba85fffc2d59e20dd05896d18e597880/historias-de-usuario/HU-008) | @EmmanuelVilla12 | Aprobada externamente (v0.4); merge pendiente |
| HU-025 | [#19](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/19) | [52c88ae](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/52c88ae22238881009da451299be623fea419bdf/historias-de-usuario/HU-025) | @EmmanuelVilla12 | Cambios externos solicitados; Diego corrige |
| HU-026 | [#15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/15) | [27338da](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/27338dade17cc0198bb60ecd3bfd365cd0bdb61e/historias-de-usuario/HU-026) | Grupo 1: por confirmar | Aprobada internamente v0.4; revisión externa pendiente |
| HU-027 | [#25](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/25) | [759feaf](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/759feaf31efe88b52cb5b954810bcc3929cd1360/historias-de-usuario/HU-027) | Grupo 1: por confirmar | Aprobada internamente v0.2; revisión externa pendiente |
| HU-029 | [#20](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/20) | [c95725b](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/tree/c95725be5452060bf6f4ee37bf3ccb7265ddc2f6/historias-de-usuario/HU-029) | @emanuelcastanoespinoza-creator | Cambios externos solicitados; Diego corrige |

## Hallazgos transversales y acciones

| Hallazgo | Evidencia | Tratamiento |
|---|---|---|
| Oráculos observables y registro de ruta | #14, SCR-INT-NAV-009 | Corregido y aprobado por Emmanuel Villa |
| Integridad de datos antes/después y sesión | #24, SCR-INT-ACC-011 | Corregido y aprobado por Emmanuel Villa |
| Coherencia del fixture y separación de pruebas complementarias | #19 | Ajuste pendiente por autor; HU-021 exige marcado manual de vencimiento |
| Reintento reproducible y contador observado | #20 | Ajuste pendiente por autor; revisión de Emanuel Castaño |
| Versiones y enlaces de documentación común | #26/#27 | Integrados; corte actualizado en esta rama |

## Lista de cierre

- [x] Inventario estructural de bancos y CSV.
- [x] Matrices y estados de diseño identificados.
- [ ] Confirmar revisiones externas de las cuatro HU restantes y cambios de Diego.
- [ ] Validación final de Manuela (#10) y cierre de 2.7 con referencias reales.
- [ ] Integrar bancos aprobados y verificar enlaces finales/Project.
- [ ] Grupo 3: revisar si llegan solicitudes y enlaces; si no, comunicar al instructor la falta de acceso/solicitud. No marcar realizado.

Ver [índice](../documentacion/Indice_entrega_EV05.md) y [matriz general](../sprint-review/Matriz_general_de_trazabilidad.md).
