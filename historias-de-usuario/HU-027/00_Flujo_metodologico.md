# Flujo metodológico del proceso de pruebas · HU-027 Conservar los filtros en la dirección

[Portada](README.md) · [Nomenclatura y codificación](00_Nomenclatura.md)

El proceso se organiza en **cuatro fases**. Cada fase recibe insumos, realiza actividades y entrega artefactos que alimentan la siguiente.

## Cadena de trazabilidad

```text
HU-027 / RF-027
   ↓  5 criterios de aceptación (Dado–Cuando–Entonces) + reglas 21–23 + 3 condiciones de calidad (RNF-002, RNF-004, RNF-005)
Escenarios ESC-INT-FIL-001 … 014  (básico, alternos, excepciones, calidad)
   ↓
Casos INT-FIL-001 … 014  → qué se comprueba
   ↓
Scripts SCR-INT-FIL-001 … 014  → cómo se comprueba
   ↓
Ejecución → resultado real → incidencia → reprueba → informe → mejora   (pendiente: no hay ambiente autorizado)
```

## Fases, actividades y artefactos

| Fase | Insumos | Actividades | Artefactos de salida |
|---|---|---|---|
| **1. Preparación** | Ficha HU-027 (pp. 56–57), reglas 21–23, RNF-002/004/005, dependencias RF-008, RF-010, RF-014 y RF-019 (filtros de cada listado) | Analizar la historia; descomponer criterios; registrar preguntas al PO; elegir tipos y técnicas; generar escenarios | [1.1](01_Preparacion/1.1_Analisis_de_la_HU.md) · [1.2](01_Preparacion/1.2_Criterios_de_aceptacion.md) · [1.3](01_Preparacion/1.3_Tipos_y_tecnicas_de_prueba.md) · [1.4](01_Preparacion/1.4_Escenarios_de_prueba.md) |
| **2. Implementación** | 14 escenarios, transición de estados de la dirección, tabla de decisión de acceso, PA-01 a PA-05 | Redactar el plan; construir la matriz; preparar datos ficticios; redactar casos y scripts; definir el ambiente; revisión por pares | [2.1](02_Implementacion/2.1_Plan_de_pruebas.md) · [2.2](02_Implementacion/2.2_Matriz_de_trazabilidad.md) · [2.3](02_Implementacion/2.3_Datos_de_prueba.md) · [2.4](02_Implementacion/2.4_Casos_de_prueba/00_Indice_de_casos.md) · [2.5](02_Implementacion/2.5_Scripts_de_prueba/_Plantilla_Script.md) · [2.6](02_Implementacion/2.6_Ambiente_de_pruebas.md) · [2.7](02_Implementacion/2.7_Revision_por_pares.md) |
| **3. Ejecución** | Banco revisado, ambiente QA, versión del producto | Planificar el orden; verificar el entorno; cargar datos; evaluar criterios de entrada; ejecutar y registrar | [3.1](03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md) · [3.2](03_Ejecucion/3.2_Registro_de_ejecucion.md) |
| **4. Evaluación** | Resultados reales y evidencias | Analizar fallos; gestionar incidencias; reprobar; consolidar informe; proponer mejoras | [4.1](04_Evaluacion/4.1_Gestion_de_incidencias.md) · [4.2](04_Evaluacion/4.2_Informe_de_resultados.md) · [4.3](04_Evaluacion/4.3_Plan_de_mejora_continua.md) |

## Puntos de control entre fases

| Paso | Pregunta de control | ¿Cumple? | Acción si no cumple |
|---|---|:-:|---|
| Preparación → Implementación | ¿Cada criterio tiene condiciones observables y las dudas están resueltas o registradas? | ☑ | Las dudas quedan registradas como PA-01 a PA-05 con su interpretación provisional. |
| Implementación → Ejecución | ¿Cada escenario tiene caso, script y datos, y la revisión por pares está cerrada? | ☐ | Caso, script y datos completos; falta la revisión interna (Juan Esteban) y la externa (Grupo 1). |
| Ejecución → Evaluación | ¿Todos los casos tienen un estado (Pasó, Falló, Bloqueado, No ejecutado)? | ☐ | Los 14 casos están en No ejecutado: no hay ambiente autorizado. |
| Evaluación → Cierre | ¿Las incidencias que impiden cumplir un criterio están verificadas y cerradas? | ☐ | No aplica mientras no haya ejecución. |

## Ubicación del flujo dentro de Scrum

| Evento o artefacto Scrum | Fase de pruebas | Qué se hace con HU-027 |
|---|---|---|
| Refinamiento del Product Backlog | 1. Preparación | Llevar PA-01 a PA-05 al profe (PO) y anotar las respuestas en 1.1 y en el acta de refinamiento. |
| Sprint Planning | 2. Implementación (plan) | Confirmar la estimación de [Sprint_1](../../Sprint_1/Estimacion_QA_HU-027.md) y la DoR. |
| Durante el Sprint (Daily Scrum) | 2 y 3 | Coordinar con HU-008 (acceso a pantallas), porque los casos 009 a 011 dependen de ese control. |
| Definición de Terminado | Criterios de salida | Cadena CA → escenario → caso → dato → script completa, revisión ajena resuelta y PR integrada. |
| Sprint Review | 4. Evaluación (informe) | Mostrar la cadena de CA-HU-027-04 hasta SCR-INT-FIL-007 (Atrás) y la de CA-HU-027-05 (enlace sin permiso). |
| Sprint Retrospective | 4. Evaluación (mejora) | Revisar si los datos compartidos entre listados fueron suficientes (ver 4.3). |
