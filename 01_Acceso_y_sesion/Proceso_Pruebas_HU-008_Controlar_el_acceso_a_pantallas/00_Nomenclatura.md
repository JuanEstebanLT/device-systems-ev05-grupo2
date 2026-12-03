# Nomenclatura y codificación

[Portada](README.md) · [Flujo metodológico](00_Flujo_metodologico.md)

Cada código identifica un solo artefacto y permite seguir la cadena **historia → criterio → escenario → caso → script → resultado → incidencia**.

## 1. Anatomía de un código de prueba

```text
   SCR - INT - ACC - 001
    │     │     │     └── Consecutivo: tres dígitos, empieza en 001
    │     │     └──────── Funcionalidad: ACC = Controlar el acceso a pantallas
    │     └────────────── Módulo: INT = Permisos, navegación y estados de interfaz (equipo 2)
    └──────────────────── Tipo de artefacto
```

## 2. Códigos de los requisitos (vienen de la especificación)

| Prefijo | Significado | Formato | En esta historia |
|---|---|---|---|
| HU | Historia de usuario | `HU-NNN` | HU-008 |
| RF | Requisito funcional | `RF-NNN` | RF-008 |
| RN | Regla de negocio | `RN-NNN` | La ficha dice que no tiene regla específica; se usan las reglas y restricciones 24–27 |
| RNF | Requisito no funcional | `RNF-NNN` | RNF-002, RNF-004, RNF-005 |
| CA | Criterio de aceptación | `CA-HU-NNN-NN` | CA-HU-008-01 a CA-HU-008-06 |

## 3. Códigos del banco de pruebas (los crea el equipo)

| Prefijo | Artefacto | Formato | Regla |
|---|---|---|---|
| ESC | Escenario | `ESC-INT-ACC-NNN` | Un escenario por condición que cambia el resultado |
| *(sin prefijo)* | Caso de prueba | `INT-ACC-NNN` | Un caso por escenario |
| SCR | Script | `SCR-INT-ACC-NNN` | Un script por caso, mismo consecutivo |
| D | Dato de prueba | `D-NNN` o `D-NNNX` | `NNN` = caso; la letra distingue variantes |
| PA | Pregunta abierta al PO | `PA-NN` | Se resuelve en el refinamiento |
| PC | Punto de control de datos | `PC-008` | Estado inicial que se restaura antes de cada caso |
| C | Corrida de ejecución | `C-NNN` | Cada ejecución o reprueba es una corrida nueva |
| INC | Incidencia | `INC-INT-ACC-NNN` | Consecutivo propio |

## 4. Códigos de esta historia

| Elemento | Valor |
|---|---|
| Módulo (`MOD`) | INT — Permisos, navegación y estados de interfaz |
| Funcionalidad (`FUN`) | ACC — Controlar el acceso a pantallas |
| Prefijo resultante | `INT-ACC` |
| ¿Se verificó que la combinación no existe? | ☑ Sí. En el repositorio los otros prefijos son INT-NAV, INT-INI, INT-SER, INT-FIL e INT-LIS. En el ejemplo del instructor `ACC` aparece como módulo (ACC-REG), no como funcionalidad. Como el código completo es distinto (`INT-ACC`), no hay choque. |

## 5. Estados

**Artefacto:** Borrador · Revisado · Aprobado · Obsoleto
**Ejecución:** No ejecutado · Pasó · Falló · Bloqueado
**Incidencia:** Nuevo → Abierto → Asignado → Corregido → Verificado → Cerrado (salidas: Rechazado, Diferido, Reabierto)

## 6. Clasificación de escenarios

| Tipo | Significado en HU-008 |
|---|---|
| Básico (*happy path*) | La persona tiene sesión y rol permitido, y la pantalla se abre (CA-04) |
| Alterno | Variante válida: retorno al destino después del ingreso, otra vía de acceso o consulta pública |
| Excepción (*error path*) | El sistema debe pedir ingreso o informar Acceso denegado |
| Calidad | Verifica RNF-004 y RNF-005 sobre los mensajes |

## 7. Nombres de archivos

| Patrón | Ejemplo |
|---|---|
| `<código>.md` por caso o script | `INT-ACC-001.md`, `SCR-INT-ACC-001.md` |
| Evidencia | `C-<corrida>_<caso>_paso<N>.png` |

## 8. Reglas de estabilidad

1. No renumerar. 2. No reutilizar códigos retirados (marcar *Obsoleto*). 3. Conservar los códigos oficiales. 4. Relación uno a uno caso–script. 5. Tres dígitos en el consecutivo.
