# Campos, reglas y vocabulario

Cada fila de **Biblioteca > Campos** dispone de controles independientes para generar, aplicar y limitar elementos. Es la principal protección contra cambios no deseados en la biblioteca. **Establecer todos los campos** aplica un mismo modo a todas las filas como punto de partida; después pueden ajustarse individualmente.

## Modos de aplicación

| Modo | Comportamiento |
| --- | --- |
| Omitir | El campo no se aplica. |
| Solo si está vacío | Se conserva el contenido existente. |
| Añadir sin borrar | Se mantiene el listado actual y se agregan términos normalizados. |
| Sobrescribir | Se sustituye el contenido existente. |

Añadir se utiliza en campos de lista. Las descripciones y nombres de ordenación suelen utilizar solo-si-está-vacío o sobrescribir.

## Campos factuales sensibles

Los desarrolladores y editores deben representar primero a las empresas principales. Con un máximo de uno, Metadata AI solicita el desarrollador o editor principal. Los límites superiores permiten incluir colaboradores, supervisores o empresas secundarias cuando el contexto los respalda.

El modo estricto evita crear compañías, clasificaciones por edad o regiones cuando la confianza es baja. No convierte un LLM en una base de datos oficial, por lo que las fuentes validadas y la revisión manual siguen siendo preferibles cuando la precisión sea crítica.

## Coherencia en listados

Etiquetas, categorías, géneros, características y clasificaciones por edad pueden fragmentarse si se escriben términos equivalentes de varias formas. Metadata AI ofrece varios controles:

- **Usar solo valores existentes de Playnite**: disponible para géneros, etiquetas, características, categorías y clasificaciones por edad. Cuando está activado, solo se aplican valores que ya existen en la base de datos de Playnite; no se crean términos nuevos para ese campo.
- **Limpieza y reutilización automática**: al organizar géneros, etiquetas o características, se quitan marcas de tienda (por ejemplo prefijos Steam) y ruido técnico, y se reutilizan grafías que ya tengas en Playnite cuando coinciden con el mismo concepto (misma clave normalizada). No garantiza textos idénticos entre modelos o idiomas distintos, pero reduce la fragmentación al rellenar una biblioteca.
- Usar memoria de vocabulario local por idioma.
- Aplicar listas negras y prefijos opcionales para etiquetas/categorías.

La memoria aprende términos utilizados anteriormente y pide que las generaciones posteriores los prefieran. Ayuda a evitar variantes equivalentes dentro del mismo idioma.

El vocabulario se puede revisar y editar en **Avanzado > Reglas**. Se oculta intencionadamente del flujo normal porque la mayoría de usuarios solo necesita su comportamiento automático. Conserva vocabularios diferentes para cada idioma de salida.

## Norma de idioma

- La prosa visible generada utiliza el idioma de salida.
- Categorías, etiquetas, géneros y características se traducen o normalizan en dicho idioma.
- Los nombres propios y empresas se conservan.
- Las URL no se modifican.
- Las marcas oficiales de clasificación se conservan.

## Series y nombres de ordenación

Cuando se solicita **Serie** u **Orden de nombre**, Metadata AI puede utilizar IGDB como fuente factual estructurada. Configura el Client ID y Client Secret de IGDB/Twitch en **Fuentes**. La consulta compara título, año y nombres alternativos, y después revisa colecciones o franquicias junto con sus lanzamientos principales.

Las posiciones siguen la secuencia cronológica real devuelta por IGDB, no solo los juegos presentes en Playnite. Si la biblioteca contiene las entregas 2 y 5 de una saga más larga, sus nombres de ordenación pueden conservar las posiciones 2 y 5 en lugar de renumerarse como 1 y 2.

La extensión no codifica sagas concretas ni inventa una posición cuando los datos son ambiguos. Los spin-offs, remakes, expansiones, ediciones y antologías se excluyen o quedan para revisión cuando no pueden situarse con seguridad. Los valores existentes se conservan según el modo de aplicación y el resultado del lote explica si IGDB no está configurado, no identificó un título o grupo fiable, o no pudo determinar el orden.

El panel **Notas de precisión** resume los campos que se benefician de límites estrictos o verificación factual. Utiliza **Solo si está vacío** en bibliotecas curadas y previsualiza los cambios dudosos de serie antes de aplicarlos.

## Enlaces

La extensión puede añadir enlaces útiles respaldados por el contexto disponible, como la página oficial, comunidad/Discord oficial o tienda. Usa solo-si-está-vacío o añadir para conservar enlaces curados manualmente.
