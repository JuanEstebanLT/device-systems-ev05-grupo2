# Proceso de pruebas · HU-027 Conservar los filtros en la dirección

**Empieza aquí:** [Flujo metodológico](00_Flujo_metodologico.md) · [Nomenclatura](00_Nomenclatura.md) · [Matriz de trazabilidad](02_Implementacion/2.2_Matriz_de_trazabilidad.md)

> Diseño de pruebas de la EV05. Los casos y scripts están listos para revisión; **no se ha ejecutado ninguna prueba**.

| Control del banco | Valor |
|---|---|
| Proyecto | Device Systems · EV05 · Equipo 2 |
| Historia | HU-027 Conservar los filtros en la dirección · RF-027 · Prioridad alta |
| Módulo | Préstamos y experiencia |
| Versión del banco | 0.2 (borrador para revisión) |
| Versión del producto | Por confirmar con el ambiente de QA |
| Responsable de elaboración | Manuela Córdoba Robledo (@robledocordoba123-cmyk) |
| Revisión interna | Juan aprobó v0.2, 30/11, control asistido. |
| Revisión externa | Esneider (@esneiderj159-ai) · aprobada |
| Última actualización | 30/11/2026 |
| Estado del artefacto | Diseño aprobado por Grupo 1 e integrado en main; ejecución pendiente |
| Estado de ejecución | No ejecutado |

**Issue:** [#6](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/6) · **Fuente:** ficha HU-027, pp. 56–57 del documento *Historias de Usuario Device Systems* · **Criterios oficiales:** 5.

## Resumen del diseño

| Medida | Valor |
|---|---|
| Criterios de aceptación | 5 (5 con diseño completo propuesto) |
| Listados cubiertos | Usuarios (HU-010), Inventario (HU-014) y Panel de préstamos (HU-019), como dice la regla 21 |
| Reglas cubiertas | 21, 22 y 23 de la ficha |
| Condiciones de calidad | RNF-002, RNF-004 y RNF-005 |
| Escenarios / casos / scripts | 14 / 14 / 14 |
| Variantes de datos | 21 |
| Preguntas abiertas al PO | 6 (PA-01 a PA-06) |
| Casos ejecutados | 0 |

## Organización del directorio

```text
HU-027/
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
| Escenario | `ESC-INT-FIL-NNN` | ESC-INT-FIL-007 · Navegación con Atrás entre dos consultas del Inventario |
| Caso | `INT-FIL-NNN` | [INT-FIL-007](02_Implementacion/2.4_Casos_de_prueba/INT-FIL-007.md) |
| Script | `SCR-INT-FIL-NNN` | [SCR-INT-FIL-007](02_Implementacion/2.5_Scripts_de_prueba/SCR-INT-FIL-007.md) |
| Dato | `D-NNN[A-D]` | D-004B · recarga del Panel filtrado por estado = Vencido |
| Incidencia | `INC-INT-FIL-NNN` | Ninguna: no hay ejecución |

## Estado de los artefactos

Borrador → Revisado (tras 2.7 y la revisión del Grupo 1) → Aprobado (aceptado por el PO) → Obsoleto (si la historia cambia).

## Cierre documental · 02/12/2026 (Colombia)

- Revisión interna registrada: Juan aprobó v0.2, 30/11, control asistido.
- Revisión externa del Grupo 1: Esneider (@esneiderj159-ai), 02/12/2026 20:38 COT, **APROBADA**, sobre [`759feaf`](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/759feaf31efe88b52cb5b954810bcc3929cd1360). Ver [conversación y aprobación del PR #25](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/25).
- Hallazgos y confirmación: Observaciones sobre plantilla correspondían a líneas eliminadas; ambas conversaciones resueltas sin cambiar banco. 5/5 completos propuestos.
- Integración: [merge `82cf1f2`](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/commit/82cf1f2a15f4c552be6740ded8f253d545f18a08) en `main`. Las secciones anteriores conservan el historial del diseño y de las observaciones; este cierre actualiza sus estados.
- Alcance: aprobación del diseño documental, no aceptación del producto. Ninguna prueba ejecutada; PA y condiciones de ambiente siguen abiertas según los artefactos del banco.
