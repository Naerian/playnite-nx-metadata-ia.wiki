# Campos, reglas y vocabulario

Cada campo dispone de controles independientes para generar, aplicar y limitar elementos. Es la principal protección contra cambios no deseados en la biblioteca.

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

Etiquetas, categorías, géneros y características pueden fragmentarse si se escriben términos equivalentes de varias formás. Metadata AI ofrece tres controles:

- Preferir valores que ya existen en Playnite.
- Usar memoria de vocabulario local por idioma.
- Aplicar listas negras y prefijos opciónales para etiquetas/categorías.

La memoria aprende términos utilizados anteriormente y pide que las generaciones posteriores los prefieran. Ayuda a evitar variantes equivalentes dentro del mismo idioma.

El vocabulario se puede revisar y editar desde los ajustes. Conserva vocabularios diferentes para cada idioma de salida.

## Norma de idioma

- La prosa visible generada utiliza el idioma de salida.
- Categorías, etiquetas, géneros y características se traducen o normalizan en dicho idioma.
- Los nombres propios y empresas se conservan.
- Las URL no se modifican.
- Las marcas oficiales de clasificación se conservan.

## Nombres de ordenación

Los nombres de ordenación pueden agrupar sagas y ordenar secuelas usando un nombre base estable y una secuencia numérica cuando el título aporta información suficiente. Revisa manualmente spin-offs, remakes, subtítulos y antologías poco habituales.

## Enlaces

La extensión puede añadir enlaces útiles respaldados por el contexto disponible, como la página oficial, comunidad/Discord oficial o tienda. Usa solo-si-está-vacío o añadir para conservar enlaces curados manualmente.
