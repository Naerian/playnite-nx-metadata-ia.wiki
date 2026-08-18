# Medios

Metadata AI obtiene ilustraciones existentes; no genera imágenes mediante IA. Portadas, iconos y fondos se configuran de forma independiente. Activa fuentes y credenciales en la pestaña **Fuentes**; **Media** controla qué descargar y cómo procesarlo.

## Fuentes

| Fuente | Credenciales | Contenido habitual |
| --- | --- | --- |
| Integración de biblioteca de origen | Depende del plugin de biblioteca de Playnite | Medios o contexto factual expuesto por la integración que importó el juego. |
| Recursos públicos de Steam CDN | Ninguna | Portadas, iconos y fondos hero. |
| Capturas de Steam | Ninguna | Fondos alternativos. |
| PlayStation Store | Ninguna | Portadas y fondos de tienda. |
| Xbox Store | Ninguna | Portadas y fondos de tienda. |
| Epic Store | Ninguna | Portadas y fondos de tienda. |
| SteamGridDB | API key | Portadas, iconos y héroes de comunidad. |
| RAWG | API key | Imagen principal y capturas. |
| Wallhaven | Ninguna | Fallback opcional de fondos SFW en 16:9. |
| ScreenScraper | Cuenta de ScreenScraper y credenciales de desarrollador para la API | Portadas, iconos, capturas, fan art y otros recursos; especialmente útil para juegos emulados y retro. |
| Giant Bomb | API key | Portadas y arte promocional/de fondo; útil para juegos poco conocidos, descatalogados o mods independientes. |
| MobyGames | API key | Portadas y capturas históricas. |
| IGDB | Twitch Client ID y Client Secret | Portadas, artworks y capturas. |

Si una fuente activa necesita credenciales y no las tiene, se omite. ScreenScraper necesita tanto las credenciales de la cuenta como las credenciales de desarrollador emitidas para su API; Metadata AI no incluye una clave de desarrollador compartida. Las tiendas pueden depender de la región, cambiar su web o rechazar lecturas automatizadas; en ese caso se utiliza la siguiente fuente.

Wallhaven busca únicamente fondos SFW en formato 16:9. Primero utiliza la resolución de fondo seleccionada como filtro y, si no hay coincidencias exactas, vuelve a buscar sin una resolución mínima para que el arte a pantalla completa de menor resolución pueda revisarse.

Cada fuente aparece como un panel cerrado con un badge de estado. Abre solo la que necesites configurar. El progreso de la prueba y su resultado se muestran dentro del mismo panel, por lo que siguen visibles aunque la lista sea larga. Una conexión correcta sin candidatos significa que la fuente respondió, pero el juego de prueba no coincidió con los criterios actuales.

Las integraciones de origen pueden activarse para medios, contexto de IA y metadatos factuales estrictos. Metadata AI detecta plugins de biblioteca compatibles y permite desactivar integraciones concretas sin modificar la propia biblioteca.

## Prioridad de fuentes

Configura una lista ordenada distinta para portadas, iconos y fondos. El overlay solo muestra fuentes activas. En lotes automáticos, Metadata AI sigue ese orden y usa el fallback cuando una fuente no ofrece un candidato fiable.

La coincidencia descarta títulos débiles para evitar aplicar arte de otro juego. Los alias eliminan sufijos habituales de edición, como `(Classic)`, sin codificar juegos concretos.

## Flujo manual y automático

- Un juego: se muestra un selector. Cada pestaña de medio tiene su propia búsqueda editable y un filtro de **Resolución de candidatos**. El filtro solo controla lo que se muestra: el recorte, redimensionado y formato de salida siempre siguen la configuración global de medios guardada. Las resoluciones exactas se validan sobre la imagen real; si no está disponible la resolución solicitada, el selector cambia a la resolución compatible más cercana o a **Todas las resoluciones** cuando no existe un ajuste compatible. La búsqueda parte del título del juego tras aplicar los términos excluidos configurados para ese medio, pero puede ajustarse manualmente antes de pulsar **Buscar**. Como alternativa, puedes pegar una URL HTTP o HTTPS directa y pulsar **Previsualizar URL**, o elegir una imagen del dispositivo. Metadata AI valida la imagen, la selecciona automáticamente y le aplica las reglas habituales de recorte, redimensionado y salida. **Restaurar candidatos** recupera los candidatos ya cargados desde las fuentes configuradas. Usa el conmutador **Cuadrícula** o **Lista** según te resulte más cómodo; se recuerda la elección. Los badges de fuente, las dimensiones reales, el estilo y el estado oficial/comunidad facilitan comparar candidatos.
- Varios juegos o importación automática: la extensión selecciona según las reglas sin abrir un selector para cada juego.

Usa **Cargar más** para solicitar otra página cuando la API admita paginación.

En **Media > Descargas**, portadas, iconos y fondos tienen interruptores, modos de aplicación, formatos, términos excluidos para la búsqueda y prioridades independientes. **Buscar todos los medios** ejecuta conjuntamente todos los tipos activos. **Media > Calidad** contiene los ajustes de clasificación, recorte, compresión, seguridad y reparación.

## Formatos y tamaño final

Las portadas admiten original, dimensiones definidas por Playnite, vertical, cuadrada y horizontal/banner. **Definido por Playnite** respeta la proporción y dimensiones configuradas en Playnite.

Los fondos admiten original, Steam hero, Full HD, QHD y 4K. El valor seleccionado describe la **imagen final guardada**, no un filtro estricto de búsqueda. Una fuente 4K puede reducirse a 1080p y una pequeña puede ampliarse salvo que se active calidad estricta.

## Prioridad automática y calidad

- Prioridad por fuente favorece la primera fuente válida.
- Prioridad por resolución favorece los candidatos con más píxeles útiles para el recorte.
- Calidad estricta descarta candidatos que necesiten ampliación después del recorte.

La calidad JPEG controla compresión y espacio en disco sin cambiar las dimensiones finales.

## Logos de Extra Metadata Loader

Metadata AI puede buscar opcionalmente logos transparentes en SteamGridDB y guardarlos para Extra Metadata Loader. Requisitos:

- Extra Metadata Loader debe estar instalado.
- SteamGridDB debe estar activo y tener una API key válida en **Fuentes**.
- Debe activarse **Búsqueda y almacenamiento opcional de logos para Extra Metadata Loader** en **Media > Descargas**.

El menú contextual del juego mostrará **Buscar logo para Extra Metadata Loader**. El logo elegido se descarga en `ExtraMetadata/games` y Metadata AI solicita a Extra Metadata Loader que refresque los temas compatibles. Los logos no se generan con IA ni forman parte de los lotes automáticos de portada, icono y fondo.

## Recorte

El origen de recorte indica qué parte se conserva cuando la proporción de origen no coincide con el destino. Se puede elegir centro, arriba, abajo, izquierda o derecha. El selector manual de fondos también muestra este ajuste con etiqueta y explicación.

## Candidatos rotos o ausentes

Metadata AI valida el recurso remoto antes de aplicarlo y omite URL inexistentes/404. En automático, una fuente fallida debe dar paso a la siguiente. Si no existe una imagen fiable, el juego no se modifica y el resumen explica el problema.

La auditoría de biblioteca puede detectar archivos ausentes, imágenes ilegibles, recursos casi vacíos y baja resolución. Los medios pueden protegerse para que la reparación selectiva informe del problema, pero nunca sustituya ese campo del juego hasta desbloquearlo.
