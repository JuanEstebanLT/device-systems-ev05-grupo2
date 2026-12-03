# Registro de migración de carpetas HU · EV05

Fuente: GA-220501096-05, EV05 pp. 19 y 22. La guía exige estructura por módulo y carpeta por HU. La convención de nombres se basa en la portada de Historias de Usuario de Device Systems y el ejemplo de la guía; falta ratificación del instructor sobre nomenclatura exacta.

## Inventario de la migración

| HU | Ruta anterior (histórica) | Ruta de destino | Archivos | PR de autoría |
|---|---|---|---:|---|
| HU-007 | `historias-de-usuario/HU-007/` | [Banco](../01_Acceso_y_sesion/Proceso_Pruebas_HU-007_Presentar_navegacion_segun_permisos/) | 48 | [#14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14) |
| HU-008 | `historias-de-usuario/HU-008/` | [Banco](../01_Acceso_y_sesion/Proceso_Pruebas_HU-008_Controlar_el_acceso_a_pantallas/) | 51 | [#24](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/24) |
| HU-025 | `historias-de-usuario/HU-025/` | [Banco](../03_Prestamos_y_experiencia/Proceso_Pruebas_HU-025_Mostrar_el_inicio_segun_el_perfil/) | 71 | [#19](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/19) |
| HU-026 | `historias-de-usuario/HU-026/` | [Banco](../03_Prestamos_y_experiencia/Proceso_Pruebas_HU-026_Consultar_informacion_del_servicio/) | 42 | [#15](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/15) |
| HU-027 | `historias-de-usuario/HU-027/` | [Banco](../03_Prestamos_y_experiencia/Proceso_Pruebas_HU-027_Conservar_los_filtros_en_la_direccion/) | 49 | [#25](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/25) |
| HU-029 | `historias-de-usuario/HU-029/` | [Banco](../03_Prestamos_y_experiencia/Proceso_Pruebas_HU-029_Informar_el_estado_de_los_listados/) | 55 | [#20](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/20) |
| Total | | | **316** | **6/6 aprobadas e integradas** |

## Verificación

- Las seis HU se integraron antes de iniciar la migración. No se alteraron los PR aprobados.
- [Commit de migración](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/27fdc62f0470b02abcbc0540490e9f341a22765e): 316 archivos trasladados reutilizando sus objetos Git originales; sin cambios de contenido durante el movimiento.
- Inventario: 126 archivos base, 188 casos/scripts y dos anexos de contrato. 94 pares caso/script.
- Los seis CSV conservan su SHA y sus 138 registros; control de ancho: HU-007 31×7, HU-008 25×8, HU-025 25×6, HU-026 19×7, HU-027 21×8, HU-029 17×6.
- Las referencias activas se ajustan al nuevo destino; los enlaces a SHA históricos no se cambian. Se conserva el antiguo índice como redirección documental, sin duplicar bancos.
- La rama de cierre `chore/migrar-bancos-ev05` requiere aprobación interna y merge antes de considerar la estructura definitiva en main. Revisar navegación desde issues, índice y Project tras el merge.

No constituye ejecución de pruebas ni respuesta del PO. [Índice](../documentacion/Indice_entrega_EV05.md) · [Seguimiento](Seguimiento_EV05.md).
