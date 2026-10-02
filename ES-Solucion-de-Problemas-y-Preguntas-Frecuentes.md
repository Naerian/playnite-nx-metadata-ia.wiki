# Solución de problemas y preguntas frecuentes

## El proveedor devuelve 401 o 403

Comprueba la API key, el proveedor y los permisos de la cuenta. Las suscripciones de consumo no suelen conceder acceso a la API.

## El proveedor devuelve 402

La cuenta, el modelo o la ruta de OpenRouter requieren saldo. Comprueba el modelo y el balance. En OpenRouter utiliza el proveedor específico Free si no quieres rutas de pago.

## El proveedor devuelve 429 o indica alta demanda

Se ha alcanzado un límite de peticiones, tokens, uso diario o capacidad. Espera al reinicio, reduce el lote, cambia de modelo/proveedor o utiliza LM Studio/Ollama localmente.

## La lista de modelos está vacía o incompleta

Introduce primero la API key, aplica el proveedor y usa **Actualizar modelos**. Los proveedores solo devuelven los modelos visibles para esa cuenta y algunos endpoints compatibles no implementan el listado. El selector sigue siendo editable, por lo que puede escribirse manualmente un identificador privado o personalizado válido.

Actualizar Metadata AI o refrescar la lista no elimina el modelo guardado. Si ya no se anuncia, permanece como entrada personalizada seleccionable. Aplicar un proveedor distinto sí lo sustituye intencionadamente por el modelo predeterminado del nuevo proveedor.

## Gemini indica que el modelo seleccionado no existe

Actualiza la lista y selecciona un modelo general de texto estable disponible para el proyecto de Google AI asociado a la API key. Metadata AI oculta de la lista normal los modelos de imagen, audio, embeddings, experimentales, preview y versiones redundantes. Las suscripciones de consumo de Google y la aplicación Gemini no proporcionan por sí solas cuota de API para extensiones.

## Una prueba responde pero no encuentra candidatos

En fuentes multimedia significa que la conexión funciona, pero el juego de prueba no produjo una coincidencia útil con los filtros actuales. No implica necesariamente que la clave sea incorrecta.

## OpenRouter Free devuelve la descripción vacía

`openrouter/free` puede dirigir cada petición a modelos gratuitos diferentes. Metadata AI reintenta una vez cuando todos los tokens requeridos están vacíos. Si sigue vacío, no sobrescribe la descripción existente. Activa contexto oficial o usa un modelo/proveedor fijo para obtener más coherencia.

## La sinopsis es más corta de lo solicitado

La longitud es una instrucción, no un número determinista de palabras. Prueba un modelo mejor, reduce los campos solicitados, deja solo `{synopsis}` en la plantilla o añade una instrucción precisa.

## Los encabezados de la plantilla tienen otro idioma

Los encabezados predeterminados se localizan. El texto escrito en una plantilla personalizada es literal y debe traducirse manualmente. El contenido generado de los tokens sigue el idioma de salida.

## Las categorías o etiquetas cambian entre ejecuciones

Los LLM son probabilísticos. Activa la preferencia por valores existentes de Playnite y, si quieres, la memoria de vocabulario local. Usa añadir con cuidado, limita los elementos y revisa el vocabulario periódicamente. Al rellenar géneros, etiquetas o características, Metadata AI también limpia marcas de tienda y reutiliza grafías ya presentes en Playnite cuando coinciden; aun así puede haber pequeñas diferencias entre modelos o idiomas.

## Una fuente devuelve arte de otro juego

Actualiza a la última versión. La coincidencia actual rechaza títulos débiles y normaliza sufijos de edición. Si persiste, informa del título exacto en Playnite, fuente, plataforma y URL del candidato.

## No aparecen medios aunque la web tenga imágenes

Comprueba que la fuente esté activa para ese tipo, que la clave sea válida y que aparezca en la prioridad. Prueba **Cargar más**, relaja calidad estricta o elige un formato menos restrictivo. La web y la API pública no siempre muestran los mismos recursos.

## ¿Por qué aparecen imágenes 4K si el resultado final es 1080p?

El preset indica el tamaño final, no la resolución máxima de origen. Una fuente 4K puede ofrecer un recorte 1080p más limpio. Usa prioridad por resolución o calidad estricta para controlar la selección automática.

## La serie o el orden de nombre quedan vacíos

Configura las credenciales de IGDB en **Fuentes** y prueba la fuente. La consulta necesita identificar el título con fiabilidad y encontrar una colección o franquicia utilizable. El juego puede quedar sin cambios si es un spin-off, remake, expansión, antología o edición ambigua que no puede situarse con seguridad entre los lanzamientos principales.

El resultado del lote muestra la causa concreta. Metadata AI prefiere dejar el campo vacío o conservar el valor actual antes que inventar una posición en la serie.

## Un lote se detuvo antes de actualizar todos los juegos

La ventana final enumera los juegos no modificados y sus causas. Si el proveedor gratuito devolvió 429 o agotó cuota, Metadata AI puede haber pasado al siguiente perfil habilitado; si no, usa **Reintentar pendientes** después de esperar o cambiar de proveedor. **Copiar listado** o **Exportar listado** permiten conservar el informe. Los juegos completados antes de detenerse permanecen actualizados. La ventana de progreso debe cerrarse sola al terminar o cancelar.

## No aparece la acción de logos de Extra Metadata Loader

Instala Extra Metadata Loader, configura una API key válida de SteamGridDB y activa la integración de logos en **Media > Descargas**. Reinicia o refresca Playnite si Extra Metadata Loader se instaló mientras Playnite estaba abierto. Los logos se ofrecen como acción individual por juego y no se generan mediante IA.

## He editado la plantilla pero el juego sigue mostrando la descripción antigua

**Solo si está vacío** conserva la descripción existente de Playnite. Pon **Descripción** en **Sobrescribir**, o borra el texto actual, y vuelve a generar. **Generar y revisar** sí muestra la salida de la plantilla nueva aunque el modo sea solo si está vacío.

## ¿Dónde informo de un error?

Utiliza [GitHub Issues](https://github.com/Naerian/playnite-nx-metadata-ia/issues). Incluye versión de la extensión y Playnite, proveedor/fuente, título, acción utilizada y descripción breve. No publiques API keys.
