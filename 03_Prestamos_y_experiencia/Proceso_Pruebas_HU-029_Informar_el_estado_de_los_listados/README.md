# Plantilla del proceso de pruebas · HU-029 Informar el estado de los listados

**Empieza aquí:** [Flujo metodológico](00_Flujo_metodologico.md) · [Nomenclatura](00_Nomenclatura.md)

> Copia de trabajo. Las fases 01 a 04 están preparadas como diseño documental parcial pendiente de revisión y de resolver PA-01..PA-04. No se han ejecutado pruebas. La nomenclatura INT y sus funcionalidades son propuestas del equipo.

| Control del banco | Valor |
|---|---|
| Proyecto | Device Systems · EV05 · Equipo 2 |
| Historia | HU-029 Informar el estado de los listados · RF-029 |
| Versión del banco | 1.0 (diseño parcial; pendiente revisión) |
| Versión del producto | Pendiente de identificar antes de ejecución |
| Responsable de elaboración | Diego Bermúdez (previsto) |
| Responsable de revisión | Manuela aprobó 3c2f8d9, 02/12 20:43 COT. |
| Última actualización | 28/11/2026 |
| Estado del artefacto | Diseño aprobado por Grupo 1 e integrado en main; ejecución pendiente |
| Estado de ejecución | 17 casos No ejecutado; cobertura parcial sujeta a PA-01..PA-04 |

**Issue:** [#8](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/8) · **Criterios oficiales:** 5.

## Organización del directorio

```text
HU-029/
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
| Escenario | `ESC-INT-LIS-NNN` | `ESC-INT-LIS-001` |
| Caso | `INT-LIS-NNN` | `INT-LIS-001` |
| Script | `SCR-INT-LIS-NNN` | `SCR-INT-LIS-001` |
| Dato | `D-NNN[A-D]` | `D-001` |
| Incidencia | `INC-INT-LIS-NNN` | `INC-INT-LIS-001` |

## Estado de los artefactos

Borrador → Revisado (tras 2.7) → Aprobado (aceptado por el PO) → Obsoleto (si la historia cambia).

## Cierre documental · 02/12/2026 (Colombia)

- Revisión interna registrada: Manuela aprobó 3c2f8d9, 02/12 20:43 COT.
- Revisión externa del Grupo 1: Emanuel Castaño Espinosa (@emanuelcastanoespinoza-creator), 02/12/2026 22:06 COT, **APROBADA**, sobre [`3c2f8d9`](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/3c2f8d958c83a1716aeedf168e4c3121d3d6cdf1). Ver [conversación y aprobación del PR #20](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/20).
- Hallazgos y confirmación: Error inicial, contador observado una vez, parámetros y respuesta REG-101 confirmados; instrumento pendiente. 0/5 completos propuestos, 5 parciales.
- Integración: [merge `5e806b7`](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/5e806b71cec7572af15c86a25d81b2c1a9d55347) en `main`. Las secciones anteriores conservan el historial del diseño y de las observaciones; este cierre actualiza sus estados.
- Alcance: aprobación del diseño documental, no aceptación del producto. Ninguna prueba ejecutada; PA y condiciones de ambiente siguen abiertas según los artefactos del banco.
