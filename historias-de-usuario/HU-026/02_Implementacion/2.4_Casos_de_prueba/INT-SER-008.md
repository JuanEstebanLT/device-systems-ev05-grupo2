# INT-SER-008 · Consulta adaptable

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [Script](../2.5_Scripts_de_prueba/SCR-INT-SER-008.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INT-SER-008 |
| Nombre | Consulta adaptable |
| Descripción | Verificar consulta adaptable; riesgo: Datos recortados o inaccesibles. |
| Número de orden de ejecución | 8 |
| Requerimiento asociado | RF-026 · HU-026 · RNF-005 |
| Escenario | ESC-INT-SER-008 · Calidad |
| Tipo de prueba y técnica | No funcional / sistema · recorrido · caja negra |
| Prioridad | Media |
| Precondición | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. R-A; navegador y dimensiones de prueba registrados; tamaños propuestos, no requisitos oficiales. |
| Datos de entrada | D-008A, D-008B de [2.3 Datos](../2.3_Datos_de_prueba.md) |
| Resultado esperado | D-008A: Bloque expandible y cuatro datos legibles sin pérdida.; D-008B: Bloque expandible y cuatro datos legibles sin pérdida. |
| Postcondición | Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. |
| Evidencia requerida | Capturas completas en los dos tamaños, incluyendo dimensiones. |

Cada variante parte de su precondición; no iniciar sin ambiente confirmado. No hay ejecución acreditada.
