# Plan de migración de carpetas HU · EV05

**Corte:** 28/11/2026. Estado: propuesta de coordinación, aún no ejecutada. Fuente: GA-220501096-05, EV05, p. 19 (estructura por módulo y carpeta por HU) y p. 22 (integración aprobada y enlace definitivo).

## Rutas propuestas

La portada de Historias de usuario de Device Systems enumera Acceso y sesión, Usuarios e inventario y Préstamos y experiencia. La guía ejemplifica `02_Usuarios_e_inventario/Proceso_Pruebas_HU-013_Eliminar_usuarios_sin_prestamos/`. La numeración 01/03 y los nombres sin tildes siguientes son una convención propuesta, pendiente de ratificar con el instructor/equipo. No crear carpetas vacías de módulos sin HU asignadas.

| Ruta vigente | Ruta objetivo propuesta | Autor | Issue | PR |
|---|---|---|---|---|
| `historias-de-usuario/HU-007/` | `01_Acceso_y_sesion/Proceso_Pruebas_HU-007_Presentar_navegacion_segun_permisos/` | @JuanEstebanLT | [#3](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/3) | [#14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14) |
| `historias-de-usuario/HU-008/` | `01_Acceso_y_sesion/Proceso_Pruebas_HU-008_Controlar_el_acceso_a_pantallas/` | @robledocordoba123-cmyk | [#4](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/4) | [#24](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/24) |
| `historias-de-usuario/HU-025/` | `03_Prestamos_y_experiencia/Proceso_Pruebas_HU-025_Mostrar_el_inicio_segun_el_perfil/` | @diegobermudez098-can | [#7](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/7) | [#19](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/19) |
| `historias-de-usuario/HU-026/` | `03_Prestamos_y_experiencia/Proceso_Pruebas_HU-026_Consultar_informacion_del_servicio/` | @JuanEstebanLT | [#5](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/5) | [#15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/15) |
| `historias-de-usuario/HU-027/` | `03_Prestamos_y_experiencia/Proceso_Pruebas_HU-027_Conservar_los_filtros_en_la_direccion/` | @robledocordoba123-cmyk | [#6](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/6) | [#25](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/25) |
| `historias-de-usuario/HU-029/` | `03_Prestamos_y_experiencia/Proceso_Pruebas_HU-029_Informar_el_estado_de_los_listados/` | @diegobermudez098-can | [#8](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/8) | [#20](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/20) |

## Secuencia de coordinación

1. Confirmar la nomenclatura y ventana de migración con autores y revisores. Cada autor termina sus ajustes y sincroniza su rama. No mover carpetas en main mientras existan PR de autoría que dependan de ellas.
2. Opción preferida si se acuerda antes de la revisión externa: cada autor realiza el movimiento de su propia HU en su rama con git mv, conserva todos sus archivos y corrige enlaces relativos afectados; PR individual mantiene historial. Coordinar cambio de índice e issues desde la rama de organización. Revisión externa sobre el nuevo commit.
3. Si ya existe aprobación externa sobre la ruta anterior, no modificar silenciosamente el PR aprobado: integrar únicamente tras la aprobación exigida; luego una PR documental de migración coordinada, sin cambiar contenido de pruebas, y revisar el movimiento y enlaces antes de entregar. No duplicar bancos. 
4. Comprobar archivos de las cuatro fases, igualdad de contenido salvo correcciones de enlaces, trazabilidad CA→escenario→caso→dato→script, enlaces de índice, issues, PR y matriz general, recorrido y actas. Conservar enlaces históricos fijados a SHA como evidencia del antes/después. Ajustar referencias activas a la nueva ruta.
5. Validar desde el Project que cada issue abre la carpeta definitiva en main y su PR; registrar evidencia de revisión y actualizar estado solo tras DoD. No usar force push, borrar ramas activas ni modificar archivos de otros autores sin coordinación.

## Control de avance

| HU | Migrada | Enlaces verificados | Revisión externa |
|---|---|---|---|
| HU-007 | No | Pendiente | Pendiente |
| HU-008 | No | [#24](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/24) | Pendiente |
| HU-025 | No | Pendiente | Pendiente |
| HU-026 | No | Pendiente | Pendiente |
| HU-027 | No | [#25](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/25) | Pendiente |
| HU-029 | No | Pendiente | Pendiente |

[Asignaciones](Matriz_asignacion_HU.md) · [Issue #1](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/1) · [PR #16](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/16).


**Seguimiento 30/11/2026:** seis PR abiertos; conservar rutas durante ajustes y revisiones. No se ha ejecutado la migración; evitar que un movimiento invalide aprobaciones sin coordinación.
