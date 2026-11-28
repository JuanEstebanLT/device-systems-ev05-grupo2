# Plantilla del proceso de pruebas · HU-027 Conservar los filtros en la dirección

**Empieza aquí:** [Flujo metodológico](00_Flujo_metodologico.md) · [Nomenclatura](00_Nomenclatura.md)

> Copia de trabajo de la plantilla del instructor. Completar y contrastar con los criterios originales. No se han diseñado ni ejecutado pruebas. La nomenclatura INT y sus funcionalidades son propuestas del equipo.

| Control del banco | Valor |
|---|---|
| Proyecto | Device Systems · EV05 · Equipo 2 |
| Historia | HU-027 Conservar los filtros en la dirección · RF-027 |
| Versión del banco | 0.1 (borrador) |
| Versión del producto | ___ |
| Responsable de elaboración | Manuela Córdoba Robledo (previsto) |
| Responsable de revisión | Juan Esteban Lezcano Tejada (previsto; pendiente) |
| Última actualización | __/__/____ |
| Estado del artefacto | Borrador |
| Estado de ejecución | No ejecutado |

**Issue:** [#6](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/6) · **Criterios oficiales:** 5.

## Organización del directorio

```text
HU-027/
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
| Escenario | `ESC-INT-FIL-NNN` | ___ |
| Caso | `INT-FIL-NNN` | ___ |
| Script | `SCR-INT-FIL-NNN` | ___ |
| Dato | `D-NNN[A-D]` | ___ |
| Incidencia | `INC-INT-FIL-NNN` | ___ |

## Estado de los artefactos

Borrador → Revisado (tras 2.7) → Aprobado (aceptado por el PO) → Obsoleto (si la historia cambia).
