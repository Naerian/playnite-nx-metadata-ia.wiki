# Proveedores de IA

Metadata AI admite servicios en la nube, modelos locales y endpoints personalizados compatibles con OpenAI. Las suscripciones de consumo como ChatGPT Plus, Claude Pro o la aplicación Gemini no suelen incluir uso de API para extensiones de terceros.

## Comparación de proveedores

| Proveedor | Coste | Uso recomendado |
| --- | --- | --- |
| Groq | Nivel gratuito con límites | Punto de partida rápido y sencillo en la nube. |
| Gemini | API gratuita con límites | Buena calidad general y salida multilingüe. |
| OpenRouter Free | Router gratuito con disponibilidad limitada | Acceso a modelos gratuitos variables; la coherencia puede cambiar. |
| Cerebras | Nivel gratuito con límites | Inferencia rápida cuando hay disponibilidad. |
| Mistral | Modo Studio Free con límites | Alternativa multilingüe en la nube. |
| LM Studio | Gratuito, usa el PC | Uso privado local con gestor gráfico de modelos. |
| Ollama | Gratuito, usa el PC | Servicio local ligero y gestión de modelos por comandos. |
| OpenAI | Facturación de API independiente | Salida estructurada fiable con modelos compatibles. |
| Claude | Facturación de API independiente | Buena redacción y seguimiento de instrucciones. |
| OpenRouter | Gratuito o de pago según el modelo | Gran variedad de modelos mediante una sola API. |
| Personalizado | Depende del endpoint | Servicios autoalojados o compatibles. |

## Configuración normal

1. Selecciona el proveedor.
2. Pulsa **Aplicar proveedor**. Esto rellena el endpoint recomendado y, cuando se cambia de proveedor, un modelo predeterminado compatible.
3. Usa **Abrir página del proveedor** para obtener la clave necesaria.
4. Conserva el endpoint sugerido salvo que la documentación indique otro.
5. Elige un modelo en la lista editable o introduce manualmente un identificador válido.
6. Usa **Actualizar modelos** cuando haya cambiado la cuenta del proveedor o el servidor local.
7. Pulsa **Probar proveedor**.

El endpoint es una opción avanzada. Un usuario normal debe conservar el del proveedor. Cámbialo solo para un proxy, un servicio autoalojado o un endpoint compatible específico.

## Consulta de modelos y valores personalizados

Metadata AI consulta el listado de modelos del proveedor al abrir la configuración y después de aplicar un proveedor. El botón de actualización repite la consulta cuando sea necesario. Los servicios compatibles con OpenAI, Gemini, Anthropic, LM Studio y Ollama pueden devolver distinta información, y los permisos de la cuenta pueden limitar el resultado.

El selector sigue siendo editable. Un modelo guardado o escrito manualmente nunca se elimina solo porque no aparezca en la respuesta. Actualizar la lista o la extensión conserva el valor exacto. Aplicar el mismo proveedor también lo mantiene; seleccionar otro proveedor carga intencionadamente su modelo predeterminado.

En Gemini se ocultan embeddings, modelos de imagen o audio, versiones experimentales, previews y alias redundantes porque Metadata AI necesita un modelo general de generación de texto. Un modelo oculto puede seguir introduciéndose manualmente.

## Proveedores gratuitos y locales

Los niveles gratuitos tienen límites de peticiones, tokens, uso diario o capacidad. Pueden responder lentamente, rechazar temporalmente una petición o cambiar sus modelos. Metadata AI desactiva el botón durante la prueba y muestra progreso y cancelación.

LM Studio y Ollama no tienen cuota externa, pero la velocidad y calidad dependen del modelo descargado y del equipo. Mantén el servidor activo, carga o instala el modelo deseado y actualiza la lista. El nombre local debe coincidir exactamente con el identificador expuesto por el servidor.

## Uso y límites

El panel **Uso y límites** conserva la última información que el proveedor expone. Algunos muestran crédito restante; otros solo cabeceras de peticiones/tokens o un enlace a su panel. Actualizar el uso puede enviar una petición mínima y consumir una pequeña parte de la cuota.

La página **Resumen** muestra el proveedor, modelo, endpoint, campos activos, plantillas, fuentes multimedia, automatización y ajustes de fiabilidad. El resultado de la prueba aparece como un badge de estado y no sustituye la configuración guardada.

## Comportamiento factual

Con el contexto oficial activado, Metadata AI intenta recoger primero datos fiables de Steam, PlayStation, Xbox o Epic y pide al modelo que los traduzca, resuma y normalice. Los metadatos actuales de Playnite también se pueden usar, normalizar o ignorar.

Ningún modelo es una base de datos factual. Si no existe contexto fiable, el texto descriptivo puede inferirse a partir del nombre y los metadatos actuales. Para el comportamiento más seguro:

- Activa el contexto oficial.
- Usa los metadatos actuales como contexto o normalízalos.
- Activa el modo estricto para compañías, edad y región.
- Utiliza solo-si-está-vacío en campos sensibles.
- Revisa resultados individuales antes de procesar lotes.

## Idioma de salida

El texto visible, categorías, etiquetas y características generadas deben usar el idioma de salida. Los nombres propios, compañías, URL y marcas oficiales como `PEGI 16` o `ESRB Teen` se conservan.
