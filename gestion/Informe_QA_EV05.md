# Informe transversal de calidad documental · EV05 · Equipo 2

Cierre de diseño y migración. Apoyo a issue #10; informe preliminar revisado por Manuela en [PR #28](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/28). El nuevo corte y la migración fueron revisados y aprobados por Manuela en [PR #29](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/29), integrado en main. No es informe de ejecución.

| HU | Archivos base | Casos | Scripts | Registros CSV | CA completos propuestos | CA parciales |
|---|---:|---:|---:|---:|---:|---:|
| 007 | 21 | 13 | 13 | 31 | 6 | 1 |
| 008 | 21 | 15 | 15 | 25 | 5 | 1 |
| 025 | 21 | 25 | 25 | 25 | 1 | 4 |
| 026 | 21 | 10 | 10 | 19 | 3 | 2 |
| 027 | 21 | 14 | 14 | 21 | 5 | 0 |
| 029 | 21 | 17 | 17 | 17 | 0 | 5 |
| Total | 126 | 94 | 94 | 138 | 20 | 13 |

## Evidencia del control

- 316 archivos trasladados (126 base, 188 casos/scripts, dos anexos de contrato). Todos reutilizan los blobs previos; [commit de migración](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/27fdc62f0470b02abcbc0540490e9f341a22765e).
- Verificación posterior al movimiento: seis CSV con SHA idéntico y 138 registros estructuralmente válidos, anchos 7/8/6/7/8/6 respectivamente.
- 33/33 CA asociados; 60,61 % completos propuestos, 39,39 % parciales. Matriz general 33 filas y 19 columnas. No equivale a inspección exhaustiva de cada paso ni a ejecución.
- 6/6 revisiones externas aprobadas, PR de autoría integrados; evidencias en 2.7, SHA y PR.

| HU | Revisor externo | PR aprobado | Banco migrado |
|---|---|---|---|
| HU-007 | @EmmanuelVilla12 | [#14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14) | [Carpeta](../01_Acceso_y_sesion/Proceso_Pruebas_HU-007_Presentar_navegacion_segun_permisos/) |
| HU-008 | @EmmanuelVilla12 | [#24](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/24) | [Carpeta](../01_Acceso_y_sesion/Proceso_Pruebas_HU-008_Controlar_el_acceso_a_pantallas/) |
| HU-025 | @EmmanuelVilla12 | [#19](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/19) | [Carpeta](../03_Prestamos_y_experiencia/Proceso_Pruebas_HU-025_Mostrar_el_inicio_segun_el_perfil/) |
| HU-026 | @jhoncardona-dev | [#15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/15) | [Carpeta](../03_Prestamos_y_experiencia/Proceso_Pruebas_HU-026_Consultar_informacion_del_servicio/) |
| HU-027 | @esneiderj159-ai | [#25](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/25) | [Carpeta](../03_Prestamos_y_experiencia/Proceso_Pruebas_HU-027_Conservar_los_filtros_en_la_direccion/) |
| HU-029 | @emanuelcastanoespinoza-creator | [#20](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/20) | [Carpeta](../03_Prestamos_y_experiencia/Proceso_Pruebas_HU-029_Informar_el_estado_de_los_listados/) |

## Hallazgos y seguimiento

HU-007/008: oráculos, sesión y registros comparados; HU-025: vencimiento manual, prueba complementaria y fixture; HU-027: comentarios sobre líneas eliminadas resueltos; HU-029: reintento reproducible y parámetros; HU-026: observación no bloqueante de PA-02 sobre campo omitido. Las aprobaciones validan diseño, no ejecución ni aceptación del producto. Mantener preguntas y ambiente pendientes.

- [x] Seis bancos integrados, aprobaciones externas verificadas.
- [x] Inventario y migración preparados, CSV validados.
- [x] PR #29 integrado; enlaces de cierre de HU actualizados y Project sincronizado (13 de 13 issues cerrados al cierre del 03/12).
- [x] Grupo 3: Revisión saliente al Grupo 3 completada el 03/12/2026: seis PR aprobados (#7 y #11 por Juan Esteban, #10 y #12 por Manuela, #8 y #9 por Diego) e integrados por el Grupo 3; issues #21–23 cerrados.
- [x] Sprint Review, acta y retrospectiva MEJ-01 integradas en PR #32.
- [ ] Ensayo colectivo y acceso efectivo del instructor no acreditados por separado.

[Índice](../documentacion/Indice_entrega_EV05.md) · [Matriz](../sprint-review/Matriz_general_de_trazabilidad.md) · [Registro de migración](../00_Organizacion/Plan_de_migracion_HU.md).

Cierre al 03/12/2026: 13/13 issues cerrados como completados y Project #8 en Hecho (captura del líder). Sprint Review realizada con valoración favorable sin observaciones; entrega final en Classroom confirmada por el líder. [PR #32](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/32) aprobado por Manuela e integrado en main ([a9d1645](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/a9d16452350b13ec5d04c4b047317486c7d7db92)). No se acredita ejecución de pruebas, respuesta a las preguntas abiertas, acceso efectivo desde la cuenta del instructor ni calificación.
