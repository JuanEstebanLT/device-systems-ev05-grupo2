# Definition of Done (DoD) del diseño

Propuesta para validación del equipo; no constituye acta de reunión ni compromiso aprobado.

- [ ] CA originales y RNF pertinentes trazados a escenarios, casos, datos ficticios y scripts; explicar cobertura parcial y resolver dudas que impiden el compromiso.
- [ ] Cada caso tiene script con el mismo consecutivo; pasos, verificación y oráculo observables y reproducibles sin ayuda del autor.
- [ ] Datos Markdown y CSV concordantes; ambiente previsto, bloqueos y límites explícitos.
- [ ] Grupo 1 realiza recorrido de escritorio de un CA de riesgo, verifica toda la matriz y registra hallazgos en 2.7 y PR; autor corrige o justifica y revisor verifica.
- [ ] PR aprobada por la persona designada del Grupo 1; conversaciones resueltas; rama integrada en main; issue, carpeta definitiva e índice enlazados.
- [ ] Tablero actualizado a Hecho únicamente al cumplir la DoD; sin resultados de ejecución ficticios.

Fuente: guía EV05 pp. 20–22. La aprobación interna es control previo; no sustituye la externa. Las casillas son definición de salida, no certificación actual.


## Control de cierre del diseño

- [x] Seis aprobaciones externas del Grupo 1 verificadas y seis merges de autoría.
- [x] Inventario de 94 pares caso/script, 33 CA asociados, 138 registros CSV con estructura válida y cero resultados de ejecución acreditados.
- [x] Migración de 316 archivos mediante conservación de blobs y enlaces de los documentos comunes, en la rama de cierre.
- [ ] Aprobación e integración del PR de cierre; comprobar acceso y enlaces definitivos desde el índice y los issues.
- [ ] Sincronizar Project #8 con los issues y verificar DoD, sin afirmar respuestas del PO ni ejecutar pruebas ficticias.

Las preguntas técnicas abiertas, incluidos CA parciales y la observación de Jhon sobre PA-02 de HU-026, no se convierten en criterios cumplidos. Consultar [informe QA](../gestion/Informe_QA_EV05.md) y [registro de migración](Plan_de_migracion_HU.md).
