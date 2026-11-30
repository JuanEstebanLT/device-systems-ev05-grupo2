# Guía de contribución

1. Revisar el issue asignado y moverlo a Ready o In Progress según corresponda.
2. Actualizar main local con `git switch main` y `git pull --ff-only`.
3. Crear una rama `docs/<numero>-hu-xxx` o `chore/<numero>-descripcion`.
4. Elaborar exclusivamente los artefactos del issue. Usar datos ficticios y los identificadores originales de HU, criterios, casos y scripts.
5. Revisar cambios con `git status` y `git diff`, hacer commit descriptivo y publicar la rama.
6. Abrir un pull request hacia main, vincular el issue con `Closes #numero` cuando el PR resuelva todo el trabajo y mover la tarjeta a In Review.
7. Otro integrante realiza control interno; el revisor designado por Grupo 1 contrasta toda la matriz y recorre un CA de riesgo sin ayuda, registra hallazgos en 2.7 y PR. Grupo 2 revisa todas las HU de Grupo 3.
8. Corregir y solicitar una nueva aprobación cuando corresponda. Integrar PR de HU solo con aprobación del revisor externo designado por Grupo 1 y conversaciones resueltas.
9. Confirmar DoD, enlazar carpeta definitiva e issue/PR, mover a Done y eliminar la rama temporal.

No se permiten cambios directos en main, pruebas ejecutadas ficticias ni publicación de datos personales, secretos o material académico original sin permiso.

## Criterio de cobertura

Contar criterios completamente cubiertos por casos diseñados, no el número de casos. Registrar cobertura parcial y ausencias por separado. Una revisión de diseño no demuestra que una prueba haya sido ejecutada.
