# Nomenclatura y codificación

[Portada](README.md) · [Flujo metodológico](00_Flujo_metodologico.md)

Cada código identifica un solo artefacto y permite seguir la cadena **historia → criterio → escenario → caso → script → resultado → incidencia**.

## 1. Anatomía de un código de prueba

```text
   SCR - INT - FIL - 001
    │     │     │     └── Consecutivo: tres dígitos, empieza en 001
    │     │     └──────── Funcionalidad: FIL = Conservar los filtros en la dirección
    │     └────────────── Módulo: INT = Permisos, navegación y estados de interfaz (equipo 2)
    └──────────────────── Tipo de artefacto
```

## 2. Códigos de los requisitos (vienen de la especificación)

| Prefijo | Significado | Formato | En esta historia |
|---|---|---|---|
| HU | Historia de usuario | `HU-NNN` | HU-027 |
| RF | Requisito funcional | `RF-NNN` | RF-027 (depende de RF-008, RF-010, RF-014 y RF-019) |
| RN | Regla de negocio | `RN-NNN` | La ficha dice "sin regla específica"; se usan las reglas y restricciones 21–23 |
| RNF | Requisito no funcional | `RNF-NNN` | RNF-002, RNF-004, RNF-005 |
| CA | Criterio de aceptación | `CA-HU-NNN-NN` | CA-HU-027-01 a CA-HU-027-05 |

## 3. Códigos del banco de pruebas (los crea el equipo)

| Prefijo | Artefacto | Formato | Regla |
|---|---|---|---|
| ESC | Escenario | `ESC-INT-FIL-NNN` | Un escenario por condición que cambia el resultado |
| *(sin prefijo)* | Caso de prueba | `INT-FIL-NNN` | Un caso por escenario |
| SCR | Script | `SCR-INT-FIL-NNN` | Un script por caso, mismo consecutivo |
| D | Dato de prueba | `D-NNN` o `D-NNNX` | `NNN` = caso; la letra distingue variantes |
| PA | Pregunta abierta al PO | `PA-NN` | Se resuelve en el refinamiento |
| PC | Punto de control de datos | `PC-027` | Estado inicial que se restaura antes de cada caso |
| C | Corrida de ejecución | `C-NNN` | Cada ejecución o reprueba es una corrida nueva |
| INC | Incidencia | `INC-INT-FIL-NNN` | Consecutivo propio |

## 4. Códigos de esta historia

| Elemento | Valor |
|---|---|
| Módulo (`MOD`) | INT — Permisos, navegación y estados de interfaz |
| Funcionalidad (`FUN`) | FIL — Conservar los filtros en la dirección |
| Prefijo resultante | `INT-FIL` |
| ¿Se verificó que la combinación no existe? | ☑ Sí. Los otros prefijos del repositorio son INT-NAV, INT-ACC, INT-INI, INT-SER e INT-LIS. |

## 5. Estados

**Artefacto:** Borrador · Revisado · Aprobado · Obsoleto
**Ejecución:** No ejecutado · Pasó · Falló · Bloqueado
**Incidencia:** Nuevo → Abierto → Asignado → Corregido → Verificado → Cerrado (salidas: Rechazado, Diferido, Reabierto)

## 6. Clasificación de escenarios

| Tipo | Significado en HU-027 |
|---|---|
| Básico (*happy path*) | Se aplican filtros y la dirección los representa (CA-01) |
| Alterno | Se recupera la consulta por otra vía: recarga, pestaña nueva, otra sesión o Atrás |
| Excepción (*error path*) | El enlace de un listado protegido no da acceso a quien no tiene sesión o rol |
| Calidad | Verifica RNF-004 y RNF-005 sobre los filtros |

## 7. Nombres de archivos

| Patrón | Ejemplo |
|---|---|
| `<código>.md` por caso o script | `INT-FIL-001.md`, `SCR-INT-FIL-001.md` |
| Evidencia | `C-<corrida>_<caso>_paso<N>.png` |

## 8. Reglas de estabilidad

1. No renumerar. 2. No reutilizar códigos retirados (marcar *Obsoleto*). 3. Conservar los códigos oficiales. 4. Relación uno a uno caso–script. 5. Tres dígitos en el consecutivo.
