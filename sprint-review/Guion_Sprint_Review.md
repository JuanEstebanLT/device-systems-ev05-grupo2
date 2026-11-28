# Guion de Sprint Review · EV05 · Equipo 2

**Versión:** 0.1 · Propuesta para ensayo y revisión del equipo.
**Duración:** 15 minutos.
**Alcance:** diseño de pruebas; no demostración de ejecución ni aprobación del producto.

## Distribución propuesta

| Tiempo | Intervención | Responsable propuesto | Material |
|---|---|---|---|
| 00:00–02:00 | Apertura y cobertura | Juan Esteban Lezcano | [Tablero](https://github.com/users/JuanEstebanLT/projects/8) y [matriz provisional](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/17) |
| 02:00–05:00 | Caso habitual INT-NAV-002 | Manuela Córdoba | [Recorrido](Recorrido_de_casos.md) |
| 05:00–08:00 | Excepción INT-NAV-009 | Diego Bermúdez | [Recorrido](Recorrido_de_casos.md) |
| 08:00–10:00 | Revisión y cambio documental | Manuela Córdoba | [PR #13](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/13), [PR #14](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/14) |
| 10:00–13:00 | Diálogo con el cliente | Equipo completo; Diego registra | [Acta](Acta_de_Sprint_Review.md) |
| 13:00–15:00 | Confirmación de acuerdos y cierre | Juan Esteban; Diego registra | [Acta](Acta_de_Sprint_Review.md) |

## Apertura · 2 minutos

**Juan Esteban:** Buenos días. Somos el equipo 2 y nuestro alcance es el módulo Permisos, navegación y estados de interfaz de Device Systems. El backlog comprende HU-007, HU-008, HU-025, HU-026, HU-027 y HU-029, con 33 criterios de aceptación. El propósito es revisar si nuestros escenarios representan las necesidades de la operación. Estamos presentando el diseño de las pruebas, no resultados de ejecución.

Abrir el tablero y la matriz general. Antes de la sesión, sustituir los indicadores por la versión consolidada verificada. Al corte de preparación del 27 de noviembre de 2026 (Colombia), hay 9 criterios con diseño completo propuesto, 3 parciales y 21 pendientes de verificar; corresponden a 27,27 %, 9,09 % y 63,64 % de 33. No confundir los pendientes con fallos del producto. Indicar cuáles HU están realmente entregadas y revisadas en ese momento.

Elegimos HU-007 por el impacto de los permisos en las funciones y los registros. La navegación debe facilitar el acceso legítimo, pero no sustituye la autorización.

## Recorrido guiado · 6 minutos

**Manuela (3 min):** Abrimos el issue #3 desde el tablero. En su ficha y matriz localizamos CA-HU-007-02, luego INT-NAV-002 y SCR-INT-NAV-002. Explicamos la cuenta ficticia U01 con sesión de usuario y las condiciones previas. Recorremos los cuatro pasos del caso habitual: menú, opciones de cuenta y consulta, ausencia de acciones de gestión y apertura de Mis préstamos. El cliente puede distinguir los resultados correctos de una opción indebidamente ofrecida o una función legítima inaccesible. Mostramos el resultado esperado, no una captura simulada de una ejecución.

**Diego (3 min):** Contrastamos CA-HU-007-06, INT-NAV-009 y SCR-INT-NAV-009. Con U01 y el equipo ficticio E00, se plantea abrir directamente la dirección protegida de edición. La dirección real y el ambiente todavía deben confirmarse. Esperamos Acceso denegado, que no aparezca la pantalla de edición, que la sesión siga vigente y que E00 no cambie. Explicamos RNF-002, así como los casos separados RNF-004 y RNF-005 de teclado y visualización adaptable. El criterio CA-06 sigue parcial hasta aclarar rutas y contrato; no damos por demostrada la autorización.

## Revisión y diálogo · 5 minutos

**Manuela (2 min):** En el PR #13 se observó que el informe 4.2 de las plantillas tenía solo las tres primeras filas de criterios. En el PR #14, la HU-007 incorporó CA-01 a CA-07 y las condiciones RNF-002, RNF-004 y RNF-005. Mostrar el comentario y el cambio verificable en Files changed. La revisión del diseño HU-007 sigue pendiente salvo que el equipo disponga de una aprobación posterior verificable. No presentar la aprobación de las plantillas como aprobación de este diseño.

**Equipo (3 min):** Preguntar qué situación frecuente falta, qué consecuencia tendría un acceso indebido y qué comportamiento espera el cliente cuando un usuario abre una dirección de gestión sin permiso. Escuchar la respuesta, clasificarla como aclaración del criterio, nueva solicitud o duda y anotarla en el acta. No convertir una propuesta nueva en requisito acordado sin confirmación.

## Cierre · 2 minutos

**Juan Esteban:** Leer en voz alta cada acuerdo que realmente se haya registrado, confirmando HU/criterio, observación, decisión o duda, responsable y fecha acordada. Indicar los cambios que se llevarán al backlog, matriz y artefactos. Si no se resolvió una duda, dejarla explícita. Agradecer la revisión.

## Fuentes y comprobación

- Guía del instructor, *Sprint Review Cliente: Diseño de Pruebas*, secciones Qué llevar y Cómo conducir la conversación.
- *Historias de Usuario Device Systems*, pp. 14–15 (paginación impresa), HU-007.
- [Issue #12](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/issues/12) y [PR #17](https://github.com/JuanEstebanLT/device-systems-ev05-grupo2/pull/17).
- [Lista de verificación](Lista_de_verificacion.md). La asignación de intervenciones y selección de HU son propuestas hasta acordarlas en equipo.
