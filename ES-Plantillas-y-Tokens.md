# Plantillas y tokens

Las plantillas controlan la estructura de la descripción de Playnite. No deciden que campos se aplican; esas reglas se encuentran en **Campos**.

## Plantillas HTML

Playnite representa HTML en las descripciones. Utiliza párrafos, encabezados y listas para evitar un bloque apelotonado:

```html
<p>{synopsis}</p>

<h3>Características principales</h3>
{features}
```

El texto escrito directamente en una plantilla es literal. Si escribes un encabezado en español, seguira en español aunque el idioma de salida sea inglés. La extensión localiza los encabezados de las plantillas predeterminadas, pero el usuario debe traducir los encabezados personalizados.

## Tokens disponibles

| Token | Contenido |
| --- | --- |
| `{short}` | Descripción breve de un bloque. |
| `{synopsis}` | Sinopsis amplia; puede contener varios párrafos según su longitud. |
| `{premise}` | Punto de partida narrativo o conceptual. |
| `{gameplay}` | Bucle principal de juego y mecánicas. |
| `{tone}` | Tono y estilo de presentacion. |
| `{setting}` | Mundo, lugar o época. |
| `{perspective}` | Cámara o punto de vista. |
| `{playModes}` | Un jugador, cooperativo, online, multijugador local, PvP y modos similares. |
| `{estimatedLength}` | Duración aproximada cuando existe información suficiente. |
| `{similarGames}` | Comparaciones; omite este token si no quieres nombrar otros juegos. |
| `{notes}` | Información editorial adicional. |
| `{features}` | Lista concisa de características. |
| `{recommendedFor}` | Perfil de jugador recomendado. |
| `{genres}` | Lista de géneros. |
| `{tags}` | Lista de etiquetas. |
| `{developers}` | Desarrolladores. |
| `{publishers}` | Editores. |
| `{ageRatings}` | Clasificaciones oficiales por edad. |
| `{regións}` | Regiones. |
| `{categories}` | Lista de categorías. |

Solo los tokens presentes en la plantilla activa necesitan contenido para construir la descripción. Otros campos generados pueden seguir aplicándose a Playnite según la pestaña **Campos**.

## Longitud de tokens

Los tokens de texto tienen opciones corta, media, larga y extralarga independientes. Para la sinopsis se solicita aproximadamente:

- Corta: un párrafo.
- Media: dos párrafos.
- Larga: tres párrafos.
- Extralarga: cuatro o cinco párrafos.

La longitud real puede variar según el proveedor y el modelo. Los modelos gratuitos pequenos pueden respetar peor estructuras largas.

## Plantillas guardadas y reglas

Puedes guardar varias plantillas y restaurar las predeterminadas. Las reglas permiten seleccionar una plantilla según género, plataforma o fuente de biblioteca. Conserva una plantilla activa general como fallback.

## Plantilla recomendada solo para sinopsis

```html
<p>{synopsis}</p>
```

Utiliza una sinopsis larga o extralarga, tono enciclopedico o gamer, contexto oficial y una instruccion como: `Centrate exclusivamente en este juego. No lo compares con otros juegos.`
