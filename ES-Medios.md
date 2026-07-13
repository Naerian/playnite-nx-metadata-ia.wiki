# Medios

Metadata AI obtiene ilustraciones existentes; no genera imágenes mediante IA. Portadas, iconos y fondos se configuran de forma independiente.

## Fuentes

| Fuente | Credenciales | Contenido habitual |
| --- | --- | --- |
| Recursos públicos de Steam | Ninguna | Portadas, iconos y fondos hero. |
| Capturas de Steam | Ninguna | Fondos alternativos. |
| PlayStation Store | Ninguna | Portadas y fondos de tienda. |
| Xbox Store | Ninguna | Portadas y fondos de tienda. |
| Epic Store | Ninguna | Portadas y fondos de tienda. |
| SteamGridDB | API key | Portadas, iconos y héroes de comunidad. |
| RAWG | API key | Imagen principal y capturas. |
| MobyGames | API key | Portadas y capturas historicas. |
| IGDB | Twitch Client ID y Client Secret | Portadas, artworks y capturas. |

Si una fuente activa necesita credenciales y no las tiene, se omite. Las tiendas pueden depender de la región, cambiar su web o rechazar lecturas automatizadas; en ese caso se utiliza la siguiente fuente.

## Prioridad de fuentes

Configura una lista ordenada distinta para portadas, iconos y fondos. El overlay solo muestra fuentes activas. En lotes automáticos, Metadata AI sigue ese orden y usa el fallback cuando una fuente no ofrece un candidato fiable.

La coincidencia descarta títulos debiles para evitar aplicar arte de otro juego. Los alias eliminan sufijos habituales de edición, como `(Classic)`, sin codificar juegos concretos.

## Flujo manual y automático

- Un juego: se muestra un selector. Pulsa una tarjeta para seleccionarla, consulta origen y resolución, abre la imagen en el navegador si quieres y aplica todos los cambios una sola vez.
- Varios juegos o importación automática: la extensión selecciona según las reglas sin abrir un selector para cada juego.

Usa **Cargar más** para solicitar otra página cuando la API admita páginacion.

## Formatos y tamaño final

Las portadas admiten original, dimensiones definidas por Playnite, vertical, cuadrada y horizontal/banner. **Definido por Playnite** respeta la proporción y dimensiones configuradas en Playnite.

Los fondos admiten original, Steam hero, Full HD, QHD y 4K. El valor seleccionado describe la **imagen final guardada**, no un filtro estricto de búsqueda. Una fuente 4K puede reducirse a 1080p y una pequeña puede ampliarse salvo que se active calidad estricta.

## Prioridad automática y calidad

- Prioridad por fuente favorece la primera fuente válida.
- Prioridad por resolución favorece los candidatos con más pixeles útiles para el recorte.
- Calidad estricta descarta candidatos que necesiten ampliacion después del recorte.

La calidad JPEG controla compresión y espacio en disco sin cambiar las dimensiones finales.

## Recorte

El origen de recorte indica que parte se conserva cuando la proporción de origen no coincide con el destino. Se puede elegir centro, arriba, abajo, izquierda o derecha. El selector manual de fondos también muestra este ajuste con etiqueta y explicacion.

## Candidatos rotos o ausentes

Metadata AI valida el recurso remoto antes de aplicarlo y omite URL inexistentes/404. En automático, una fuente fallida debe dar paso a la siguiente. Si no existe una imagen fiable, el juego no se modifica y el resumen explica el problema.
