# Plantilla del proceso de pruebas · HU-025 Mostrar el inicio según el perfil

**Empieza aquí:** [Flujo metodológico](00_Flujo_metodologico.md) · [Nomenclatura](00_Nomenclatura.md)

> Copia de trabajo de la plantilla del instructor. Las fases 01 a 04 están desarrolladas como diseño documental; los ajustes del control interno están aplicados y la revisión independiente/PO sigue pendiente. No se ha ejecutado ninguna prueba. La nomenclatura INT y sus funcionalidades son propuestas del equipo.

| Control del banco | Valor |
|---|---|
| Proyecto | Device Systems · EV05 · Equipo 2 |
| Historia | HU-025 Mostrar el inicio según el perfil · RF-025 |
| Versión del banco | 1.0 (borrador completo, pendiente de revisión) |
| Versión del producto | Pendiente de identificar antes de ejecución |
| Responsable de elaboración | Diego Bermúdez (previsto) |
| Responsable de revisión | Juan y Manuela confirmaron el ajuste CSV 52c88ae; aprobaciones históricas antes del cambio externo. |
| Última actualización | 29/11/2026 |
| Estado del artefacto | Diseño aprobado por Grupo 1 e integrado en main; ejecución pendiente |
| Estado de ejecución | No ejecutado (25 casos) |

**Issue:** [#7](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/7) · [PR #19](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/19) · [Matriz de trazabilidad](02_Implementacion/2.2_Matriz_de_trazabilidad.md) · **Criterios oficiales:** 5.

## Organización del directorio

```text
HU-025/
├── README.md
├── 00_Flujo_metodologico.md
├── 00_Nomenclatura.md
├── 01_Preparacion/
│   ├── 1.1_Analisis_de_la_HU.md
│   ├── 1.2_Criterios_de_aceptacion.md
│   ├── 1.3_Tipos_y_tecnicas_de_prueba.md
│   └── 1.4_Escenarios_de_prueba.md
├── 02_Implementacion/
│   ├── 2.1_Plan_de_pruebas.md
│   ├── 2.2_Matriz_de_trazabilidad.md
│   ├── 2.3_Datos_de_prueba.md  (+ .csv)
│   ├── 2.4_Casos_de_prueba/      00_Indice_de_casos.md · _Plantilla_Caso.md
│   ├── 2.5_Scripts_de_prueba/    _Plantilla_Script.md
│   ├── 2.6_Ambiente_de_pruebas.md
│   └── 2.7_Revision_por_pares.md
├── 03_Ejecucion/
│   ├── 3.1_Preparacion_de_la_ejecucion.md
│   └── 3.2_Registro_de_ejecucion.md
└── 04_Evaluacion/
    ├── 4.1_Gestion_de_incidencias.md
    ├── 4.2_Informe_de_resultados.md
    └── 4.3_Plan_de_mejora_continua.md
```

## Convención de identificadores

| Artefacto | Formato | Ejemplo con tu historia |
|---|---|---|
| Escenario | `ESC-INT-INI-NNN` | `ESC-INT-INI-001` |
| Caso | `INT-INI-NNN` | `INT-INI-001` |
| Script | `SCR-INT-INI-NNN` | `SCR-INT-INI-001` |
| Dato | `D-NNN[A-D]` | `D-017A` |
| Incidencia | `INC-INT-INI-NNN` | `INC-INT-INI-001` |

## Estado de los artefactos

Borrador → Revisado (tras 2.7) → Aprobado (aceptado por el PO) → Obsoleto (si la historia cambia).


## Cobertura y pendientes del diseño

- 5/5 criterios tienen casos asociados; la propuesta completa es 1/5 y 4/5 siguen parciales por PA-01 a PA-03. Ver [matriz](02_Implementacion/2.2_Matriz_de_trazabilidad.md) e [informe](04_Evaluacion/4.2_Informe_de_resultados.md).
- 25 casos, 25 scripts; 0 ejecutados. No hay evidencia ni defectos observados por ejecución.
- Fixture con categorías oficiales de HU-015 p. 32 y datos simbólicos ficticios; no contiene series/credenciales reales.
- Estado de correcciones del control interno: [2.7 Revisión por pares](02_Implementacion/2.7_Revision_por_pares.md).

## Cierre documental · 02/12/2026 (Colombia)

- Revisión interna registrada: Juan y Manuela confirmaron el ajuste CSV 52c88ae; aprobaciones históricas antes del cambio externo.
- Revisión externa del Grupo 1: Emmanuel Villa Valencia (@EmmanuelVilla12), 02/12/2026 21:56 COT, **APROBADA**, sobre [`aa209d9`](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/aa209d99b5d4966d8fbe00c357888e155493c026). Ver [conversación y aprobación del PR #19](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/19).
- Hallazgos y confirmación: Vencimiento manual L-003, INT-INI-025 complementario, L-004 del Usuario A e instantáneas de 015 confirmados. 1/5 completos propuestos; 4 parciales.
- Integración: [merge `c88986b`](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/c88986bba1cb02f9cb0958fe0c8596be27cde105) en `main`. Las secciones anteriores conservan el historial del diseño y de las observaciones; este cierre actualiza sus estados.
- Alcance: aprobación del diseño documental, no aceptación del producto. Ninguna prueba ejecutada; PA y condiciones de ambiente siguen abiertas según los artefactos del banco.
