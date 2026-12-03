# Proceso de pruebas · HU-008 Controlar el acceso a pantallas

**Empieza aquí:** [Flujo metodológico](00_Flujo_metodologico.md) · [Nomenclatura](00_Nomenclatura.md) · [Matriz de trazabilidad](02_Implementacion/2.2_Matriz_de_trazabilidad.md)

> Diseño de pruebas de la EV05. Los casos y scripts están listos para revisión; **no se ha ejecutado ninguna prueba**.

| Control del banco | Valor |
|---|---|
| Proyecto | Device Systems · EV05 · Equipo 2 |
| Historia | HU-008 Controlar el acceso a pantallas · RF-008 · Prioridad alta |
| Módulo | Acceso y sesión |
| Versión del banco | 0.4 (borrador para revisión) |
| Versión del producto | Por confirmar con el ambiente de QA (PA-01) |
| Responsable de elaboración | Manuela Córdoba Robledo (@robledocordoba123-cmyk) |
| Revisión interna | Diego v0.3, 01/12; aprobación histórica, reemplazada por el commit con ajuste externo. |
| Revisión externa | Emmanuel Villa Valencia (@EmmanuelVilla12) · aprobada |
| Última actualización | 30/11/2026 |
| Estado del artefacto | Diseño aprobado por Grupo 1 e integrado en main; ejecución pendiente |
| Estado de ejecución | No ejecutado |

**Issue:** [#4](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/4) · **Fuente:** ficha HU-008, pp. 16–17 del documento *Historias de Usuario Device Systems* · **Criterios oficiales:** 6.

## Resumen del diseño

| Medida | Valor |
|---|---|
| Criterios de aceptación | 6 (5 con diseño completo propuesto, 1 parcial: CA-05) |
| Reglas cubiertas | 24, 25, 26 y 27 de la ficha |
| Condiciones de calidad | RNF-002 (parcial), RNF-004 y RNF-005 |
| Escenarios / casos / scripts | 15 / 15 / 15 |
| Variantes de datos | 25 |
| Preguntas abiertas al PO | 5 (PA-01 a PA-05) |
| Casos ejecutados | 0 |

## Organización del directorio

```text
HU-008/
├── README.md
├── 00_Flujo_metodologico.md
├── 00_Nomenclatura.md
├── 01_Preparacion/          1.1 análisis · 1.2 criterios · 1.3 técnicas · 1.4 escenarios
├── 02_Implementacion/       2.1 plan · 2.2 matriz · 2.3 datos (.md y .csv) · 2.4 casos · 2.5 scripts · 2.6 ambiente · 2.7 revisión
├── 03_Ejecucion/            3.1 preparación · 3.2 registro (sin corridas)
└── 04_Evaluacion/           4.1 incidencias · 4.2 informe · 4.3 mejora
```

## Convención de identificadores

| Artefacto | Formato | Ejemplo en esta historia |
|---|---|---|
| Escenario | `ESC-INT-ACC-NNN` | ESC-INT-ACC-005 · Acceso denegado a una persona usuaria en el Panel de préstamos |
| Caso | `INT-ACC-NNN` | [INT-ACC-005](02_Implementacion/2.4_Casos_de_prueba/INT-ACC-005.md) |
| Script | `SCR-INT-ACC-NNN` | [SCR-INT-ACC-005](02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-ACC-005.md) |
| Dato | `D-NNN[A-D]` | D-009B · U01 abre por dirección Editar dispositivo E00 |
| Incidencia | `INC-INT-ACC-NNN` | Ninguna: no hay ejecución |

## Estado de los artefactos

Borrador → Revisado (tras 2.7 y la revisión del Grupo 1) → Aprobado (aceptado por el PO) → Obsoleto (si la historia cambia).

## Cierre documental · 02/12/2026 (Colombia)

- Revisión interna registrada: Diego v0.3, 01/12; aprobación histórica, reemplazada por el commit con ajuste externo.
- Revisión externa del Grupo 1: Emmanuel Villa Valencia (@EmmanuelVilla12), 02/12/2026 17:28 COT, **APROBADA**, sobre [`46df7cd`](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/46df7cd2ba85fffc2d59e20dd05896d18e597880). Ver [conversación y aprobación del PR #24](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/24).
- Hallazgos y confirmación: Comparación autorizada E00/P01 antes y después, sesión U01 observable, D-011A/B alineados. 5/6 completos propuestos; 1 parcial.
- Integración: [merge `ed03d8d`](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/ed03d8ddd160d5e395c7e3412cf029a8b36d832e) en `main`. Las secciones anteriores conservan el historial del diseño y de las observaciones; este cierre actualiza sus estados.
- Alcance: aprobación del diseño documental, no aceptación del producto. Ninguna prueba ejecutada; PA y condiciones de ambiente siguen abiertas según los artefactos del banco.
