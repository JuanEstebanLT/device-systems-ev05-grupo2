# SCR-INT-SER-008 · Consulta adaptable

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso](../2.4_Casos_de_prueba/INT-SER-008.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado:** Borrador · **Ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INT-SER-008 |
| Descripción | Consulta adaptable |
| Caso asociado | INT-SER-008 · RNF-005 |
| Antes de empezar | Ambiente QA autorizado; versión y contrato registrados; punto de control restaurado. Visitante sin sesión; R-A; navegador y dimensiones de prueba registrados; tamaños propuestos, no requisitos oficiales. |
| Variantes | D-008A, D-008B; [datos de referencia](../2.3_Datos_de_prueba.md). Repetir de manera independiente. |

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---|---|---|---|
| 1 | Paso | Configurar tamaño de pantalla de la variante. | Dimensiones registradas. |
| 2 | Paso | Localizar control de expansión. | Control visible y operable. |
| 3 | Paso | Expandir bloque. | Estado, versión, límites e ID visibles y legibles; sin pérdida por recorte. |
| 4 | Verificación | Comprobar que se puede recorrer todo el contenido. | Todos los datos pueden consultarse con el mecanismo normal de desplazamiento. |

**Al terminar:** Restablecer ambiente, conectividad y respuesta de referencia; conservar registros de negocio. No guardar secretos. Registrar solo resultados reales, primer paso divergente y evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
