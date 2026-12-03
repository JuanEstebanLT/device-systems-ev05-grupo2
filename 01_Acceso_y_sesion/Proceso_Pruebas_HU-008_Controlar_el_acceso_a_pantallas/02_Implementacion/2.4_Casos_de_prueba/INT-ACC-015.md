# INT-ACC-015 · Mensajes de solicitud de ingreso y Acceso denegado identificables con teclado, en computador y en móvil

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INT-ACC-015.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-ACC-015 |
| Nombre | Mensajes de solicitud de ingreso y Acceso denegado identificables con teclado, en computador y en móvil |
| Descripción | Verificar que la solicitud de ingreso y Acceso denegado se identifican, se leen y permiten continuar con teclado, en computador y en teléfono móvil. Riesgo que cubre: la persona no entiende por qué no entra o no puede continuar con teclado o en el teléfono. |
| Número de orden de ejecución | 15 |
| Requerimiento asociado | RF-008 · HU-008 · RNF-004; RNF-005 |
| Escenario | ESC-INT-ACC-015 · Mensajes de solicitud de ingreso y Acceso denegado identificables con teclado, en computador y en móvil · Calidad |
| Tipo de prueba y técnica | No funcional · Caja negra · Recorrido de accesibilidad y adaptación |
| Prioridad | Media |
| Precondición | Punto de control PC-008 restaurado. Navegador y dispositivos acordados en 3.1 (PA-05). Para el Acceso denegado, sesión vigente de U01. |
| Datos de entrada | D-015A, D-015B, D-015C, D-015D de [2.3 Datos](../2.3_Datos_de_prueba.md). Cada variante se ejecuta por separado desde PC-008. |
| Resultado esperado | En cada variante el mensaje es legible completo sin desplazamiento horizontal, se identifica por su título y los controles para continuar se alcanzan y activan con teclado (Tab y Enter). |
| Postcondición | Ningún registro cambia. |
| Evidencia requerida | Captura por variante y nota del recorrido con teclado. Sin contraseñas visibles. |
