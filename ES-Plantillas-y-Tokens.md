# Plantillas y tokens

Las plantillas controlan la estructura de la descripción de Playnite. No deciden qué campos se aplican; esas reglas se encuentran en **Campos**.

## Plantillas HTML

Playnite representa HTML en las descripciones. Utiliza párrafos, encabezados y listas para evitar un bloque apelotonado:

```html
<p>{synopsis}</p>

<h3>Características principales</h3>
{features}
```

El texto escrito directamente en una plantilla es literal. Si escribes un encabezado en español, seguirá en español aunque el idioma de salida sea inglés. La extensión localiza los encabezados de las plantillas predeterminadas, pero el usuario debe traducir los encabezados personalizados.

Los tokens de prosa generada se normalizan como HTML válido. Los distintos párrafos se convierten en elementos `<p>` separados y los saltos dentro de un párrafo utilizan `<br/>`. Los tokens de listas, como características, se representan como listas. Así Playnite conserva el espaciado aunque el proveedor devuelva texto plano con líneas vacías.

## Tokens disponibles

| Token | Contenido |
| --- | --- |
| `{short}` | Descripción breve de un bloque. |
| `{synopsis}` | Sinopsis amplia; puede contener varios párrafos según su longitud. |
| `{premise}` | Punto de partida narrativo o conceptual. |
| `{gameplay}` | Bucle principal de juego y mecánicas. |
| `{tone}` | Tono y estilo de presentación. |
| `{setting}` | Mundo, lugar o época. |
| `{perspective}` | Cámara o punto de vista. |
| `{playModes}` | Un jugador, cooperativo, online, multijugador local, PvP y modos similares. |
| `{estimatedLength}` | Duración aproximada cuando existe información suficiente. |
| `{similarGames}` | Comparaciones; omite este token si no quieres nombrar otros juegos. |
| `{notes}` | Información editorial adicional. |
| `{features}` | Lista concisa de características (todas en un bloque). |
| `{feature_N}` | Una característica en el índice N (empezando en 1). **Copiar** en la tabla inserta `{feature_1}`; añade `{feature_2}`, `{feature_3}`, … según necesites. Los huecos no usados se eliminan. |
| `{similar_game_N}` | Un nombre de juego similar en el índice N. **Copiar** inserta `{similar_game_1}`. Si estos tokens están en la plantilla, Metadata AI pide varios títulos comparables. |
| `{recommendedFor}` | Perfil de jugador recomendado. |
| `{genres}` | Lista de géneros. |
| `{tags}` | Lista de etiquetas. |
| `{developers}` | Desarrolladores. |
| `{publishers}` | Editores. |
| `{ageRatings}` | Clasificaciones oficiales por edad. |
| `{regions}` | Regiones. |
| `{categories}` | Lista de categorías. |

Solo los tokens presentes en la plantilla activa necesitan contenido para construir la descripción. Otros campos generados pueden seguir aplicándose a Playnite según la pestaña **Campos**. Usa **Copiar** en la tabla de tokens en lugar de escribir los placeholders a mano.

## Tokens indexados

`{feature_1}`, `{feature_2}`, `{feature_3}`, … insertan una característica individual en la posición exacta de la plantilla. Permiten controlar el diseño con más precisión que el bloque `{features}` — por ejemplo, colocar características concretas en línea dentro de una frase o construir un bloque estructurado personalizado:

```html
<p><strong>{feature_1}</strong> — {feature_2} — {feature_3}</p>
```

Cuando la plantilla contiene tokens de características indexados, la IA recibe la instrucción de generar al menos ese número de elementos. Los tokens `{feature_N}` que superen el número de características generadas se eliminan automáticamente.

`{similar_game_1}`, `{similar_game_2}`, … funcionan igual para los nombres de juegos similares. Al usar estos tokens la IA devuelve una lista real de nombres individuales (normalmente entre tres y seis títulos comparables), más fiable que dividir el texto libre de `{similarGames}`. El token `{similarGames}` sigue disponible para comparaciones en formato prosa. Si pegas la etiqueta de la tabla `{feature_N}` o `{similar_game_N}` (letra N), Metadata AI la trata como el primer hueco indexado.

## Longitud de tokens

Los tokens de texto tienen opciones corta, media, larga y extralarga independientes. Para la sinopsis se solicita aproximadamente:

- Corta: un párrafo.
- Media: dos párrafos.
- Larga: tres párrafos.
- Extralarga: cuatro o cinco párrafos.

La longitud real puede variar según el proveedor y el modelo. Los modelos gratuitos pequeños pueden respetar peor estructuras largas.

La longitud individual de cada token es una opción avanzada. La opción normal **Longitud** proporciona un punto de partida coherente, mientras que el modo avanzado permite ajustar por separado sinopsis, jugabilidad, notas y otros textos. La longitud del respaldo local de LM Studio/Ollama se configura independientemente del proveedor principal.

## Plantillas guardadas y reglas

El desplegable superior selecciona la plantilla activa. El editor permite:

- **Nueva**: crear una plantilla personalizada vacía con nombre único.
- **Duplicar**: copiar la plantilla actual antes de experimentar.
- Cambiar el nombre editando su campo.
- **Eliminar**: borrar la plantilla seleccionada después de confirmar.
- **Restaurar todas**: sustituir la colección por las predeterminadas localizadas después de confirmar; las personalizadas se eliminan.

Un badge identifica plantillas **Predeterminadas**, **Modificadas** o **Personalizadas**. Los cambios se guardan en el modelo de configuración y se hacen permanentes al guardar la ventana de ajustes de Playnite.

Las reglas se encuentran en **Avanzado > Reglas** y permiten seleccionar una plantilla según género, plataforma o fuente de biblioteca. Usa una condición por regla, como muestran las notas, y conserva una plantilla activa general como fallback.

## Plantilla recomendada solo para sinopsis

```html
<p>{synopsis}</p>
```

Utiliza una sinopsis larga o extralarga, tono enciclopédico o gamer, contexto oficial y una instrucción como: `Céntrate exclusivamente en este juego. No lo compares con otros juegos.`
