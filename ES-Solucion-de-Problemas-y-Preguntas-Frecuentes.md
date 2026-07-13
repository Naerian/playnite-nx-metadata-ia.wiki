# Solución de problemas y preguntas frecuentes

## El proveedor devuelve 401 o 403

Comprueba la API key, el proveedor y los permisos de la cuenta. Las suscripciones de consumo no suelen conceder acceso a la API.

## El proveedor devuelve 402

La cuenta, el modelo o la ruta de OpenRouter requieren saldo. Comprueba el modelo y el balance. En OpenRouter utiliza el proveedor específico Free si no quieres rutas de pago.

## El proveedor devuelve 429 o indica alta demanda

Se ha alcanzado un límite de peticiones, tokens, uso diario o capacidad. Espera al reinicio, reduce el lote, cambia de modelo/proveedor o utiliza LM Studio/Ollama localmente.

## Una prueba responde pero no encuentra candidatos

En fuentes multimedia significa que la conexión funciona, pero el juego de prueba no produjo una coincidencia útil con los filtros actuales. No implica necesariamente que la clave sea incorrecta.

## OpenRouter Free devuelve la descripción vacía

`openrouter/free` puede dirigir cada petición a modelos gratuitos diferentes. Metadata AI reintenta una vez cuando todos los tokens requeridos están vacíos. Si sigue vacío, no sobrescribe la descripción existente. Activa contexto oficial o usa un modelo/proveedor fijo para obtener más coherencia.

## La sinopsis es más corta de lo solicitado

La longitud es una instruccion, no un número determinista de palabras. Prueba un modelo mejor, reduce los campos solicitados, deja solo `{synopsis}` en la plantilla o añade una instruccion precisa.

## Los encabezados de la plantilla tienen otro idioma

Los encabezados predeterminados se localizan. El texto escrito en una plantilla personalizada es literal y debe traducirse manualmente. El contenido generado de los tokens sigue el idioma de salida.

## Las categorías o etiquetas cambian entre ejecuciones

Los LLM son probabilisticos. Activa la preferencia por valores existentes y la memoria de vocabulario local. Usa añadir con cuidado, limita los elementos y revisa el vocabulario periódicamente.

## Una fuente devuelve arte de otro juego

Actualiza a la última versión. La coincidencia actual rechaza títulos debiles y normaliza sufijos de edición. Si persiste, informa del título exacto en Playnite, fuente, plataforma y URL del candidato.

## No aparecen medios aunque la web tenga imágenes

Comprueba que la fuente esté activa para ese tipo, que la clave sea válida y que aparezca en la prioridad. Prueba **Cargar más**, relaja calidad estricta o elige un formato menos restrictivo. La web y la API pública no siempre muestran los mismos recursos.

## ¿Por qué aparecen imágenes 4K si el resultado final es 1080p?

El preset indica el tamaño final, no la resolución maxima de origen. Una fuente 4K puede ofrecer un recorte 1080p más limpio. Usa prioridad por resolución o calidad estricta para controlar la selección automática.

## Donde informo de un error?

Utiliza [GitHub Issues](https://github.com/Naerian/playnite-nx-metadata-ia/issues). Incluye versión de la extensión y Playnite, proveedor/fuente, título, acción utilizada y descripción breve. No publiques API keys.
