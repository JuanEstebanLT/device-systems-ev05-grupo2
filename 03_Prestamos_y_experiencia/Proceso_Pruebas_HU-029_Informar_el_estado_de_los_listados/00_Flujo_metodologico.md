# Flujo metodológico del proceso de pruebas · HU-029 Informar el estado de los listados

[Portada](README.md) · [Nomenclatura y codificación](00_Nomenclatura.md)

El proceso se organiza en **cuatro fases**. Cada fase recibe insumos, realiza actividades y entrega artefactos que alimentan la siguiente.

## Cadena de trazabilidad

```text
HU-029 / RF-029
   ↓  5 criterios oficiales + RNF-004, RNF-005 y RNF-008; RNF-002 cuando aplique permiso
Escenarios ESC-INT-LIS-001 … 017  (básico, alternos, excepciones, calidad)
   ↓
Casos INT-LIS-001 … 017  → qué se comprueba
   ↓
Scripts SCR-INT-LIS-001 … 017  → cómo se comprueba
   ↓
Ejecución → resultado real → incidencia → reprueba → informe → mejora
```

## Fases, actividades y artefactos

| Fase | Insumos | Actividades | Artefactos de salida |
|---|---|---|---|
| **1. Preparación** | HU-029 (pp. 60–61), sin regla RN específica; dependencias RF-028 y RNF-005; calidad RNF-004, 005 y 008 | Analizar la historia; descomponer criterios; aclarar vacíos con el PO; elegir tipos y técnicas; generar escenarios | [1.1](01_Preparacion/1.1_Analisis_de_la_HU.md) · [1.2](01_Preparacion/1.2_Criterios_de_aceptacion.md) · [1.3](01_Preparacion/1.3_Tipos_y_tecnicas_de_prueba.md) · [1.4](01_Preparacion/1.4_Escenarios_de_prueba.md) |
| **2. Implementación** | Escenarios, técnicas, preguntas resueltas | Redactar el plan; construir la matriz; preparar datos; redactar casos y scripts; definir el ambiente; revisar por pares | [2.1](02_Implementacion/2.1_Plan_de_pruebas.md) · [2.2](02_Implementacion/2.2_Matriz_de_trazabilidad.md) · [2.3](02_Implementacion/2.3_Datos_de_prueba.md) · [2.4](02_Implementacion/2.4_Casos_de_prueba/00_Indice_de_casos.md) · [2.5](02_Implementacion/2.5_Scripts_de_prueba/_Plantilla_Script.md) · [2.6](02_Implementacion/2.6_Ambiente_de_pruebas.md) · [2.7](02_Implementacion/2.7_Revision_por_pares.md) |
| **3. Ejecución** | Banco revisado, ambiente, versión del producto | Planificar el orden; verificar el entorno; cargar datos; evaluar criterios de entrada; ejecutar y registrar | [3.1](03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md) · [3.2](03_Ejecucion/3.2_Registro_de_ejecucion.md) |
| **4. Evaluación** | Resultados reales, evidencias | Analizar fallos; gestionar incidencias; reprobar; consolidar informe; proponer mejoras | [4.1](04_Evaluacion/4.1_Gestion_de_incidencias.md) · [4.2](04_Evaluacion/4.2_Informe_de_resultados.md) · [4.3](04_Evaluacion/4.3_Plan_de_mejora_continua.md) |

## Puntos de control entre fases

| Paso | Pregunta de control | ¿Cumple? | Acción si no cumple |
|---|---|:-:|---|
| Preparación → Implementación | ¿Cada criterio tiene condiciones observables y las dudas están resueltas o registradas? | Pendiente | PA-01 a PA-04 registradas. |
| Implementación → Ejecución | ¿Cada escenario tiene caso, script y datos, y la revisión por pares está cerrada? | Pendiente | Casos/datos/scripts diseñados; ambiente/revisión pendientes. |
| Ejecución → Evaluación | ¿Todos los casos tienen un estado (Pasó, Falló, Bloqueado, No ejecutado)? | Cumple para diseño | 17 No ejecutado; no hubo corrida. |
| Evaluación → Cierre | ¿Las incidencias que impiden cumplir un criterio están verificadas y cerradas? | No evaluable | No hubo ejecución ni incidencias observadas. |

## Ubicación del flujo dentro de Scrum

| Evento o artefacto Scrum | Fase de pruebas | Qué se hace con HU-029 |
|---|---|---|
| Refinamiento del Product Backlog | 1. Preparación | Analizar CA y registrar PA-01 a PA-04 para alcance, retry e identificador. |
| Sprint Planning | 2. Implementación (plan) | Acordar listado, ambiente, roles y ventana de ensayo; fechas por confirmar. |
| Durante el Sprint (Daily Scrum) | 2 y 3 | Reportar avance, preguntas y bloqueos reales; los casos siguen No ejecutado. |
| Definición de Terminado | Criterios de salida | Aplicar los criterios de 2.1; no inferir aceptación a partir del diseño. |
| Sprint Review | 4. Evaluación (informe) | Presentar cobertura de diseño y pendientes; registrar acuerdos reales. |
| Sprint Retrospective | 4. Evaluación (mejora) | Revisar acciones tras observaciones reales. |
