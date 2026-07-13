# Proveedores de IA

Metadata AI admite servicios en la nube, modelos locales y endpoints personalizados compatibles con OpenAI. Las suscripciones de consumo como ChatGPT Plus, Claude Pro o la aplicación Gemini no suelen incluir uso de API para extensiones de terceros.

## Comparación de proveedores

| Proveedor | Coste | Uso recomendado |
| --- | --- | --- |
| Groq | Nivel gratuito con límites | Punto de partida rápido y sencillo en la nube. |
| Gemini | API gratuita con límites | Buena calidad general y salida multilingüe. |
| OpenRouter Free | Router gratuito con disponibilidad limitada | Acceso a modelos gratuitos variables; la coherencia puede cambiar. |
| Cerebras | Nivel gratuito con límites | Inferencia rapida cuando hay disponibilidad. |
| Mistral | Modo Studio Free con límites | Alternativa multilingüe en la nube. |
| LM Studio | Gratuito, usa el PC | Uso privado local con gestor gráfico de modelos. |
| Ollama | Gratuito, usa el PC | Servicio local ligero y gestión de modelos por comandos. |
| OpenAI | Facturación de API independiente | Salida estructurada fiable con modelos compatibles. |
| Claude | Facturación de API independiente | Buena redacción y seguimiento de instrucciones. |
| OpenRouter | Gratuito o de pago según el modelo | Gran variedad de modelos mediante una sola API. |
| Personalizado | Depende del endpoint | Servicios autoalojados o compatibles. |

## Configuración normal

1. Selecciona el proveedor.
2. Pulsa **Aplicar proveedor**.
3. Usa **Abrir página del proveedor** para obtener la clave necesaria.
4. Conserva el endpoint sugerido salvo que la documentación indique otro.
5. Introduce un identificador de modelo válido.
6. Pulsa **Probar proveedor**.

El endpoint es una opción avanzada. Un usuario normal debe conservar el del proveedor. Cambialo solo para un proxy, un servicio autoalojado o un endpoint compatible específico.

## Proveedores gratuitos y locales

Los niveles gratuitos tienen límites de peticiones, tokens, uso diario o capacidad. Pueden responder lentamente, rechazar temporalmente una petición o cambiar sus modelos. Metadata AI desactiva el botón durante la prueba y muestra progreso y cancelación.

LM Studio y Ollama no tienen cuota externa, pero la velocidad y calidad dependen del modelo descargado y del equipo. El servidor local debe permanecer activo y el nombre del modelo debe coincidir con uno disponible.

## Uso y límites

El panel **Uso y límites** conserva la última información que el proveedor expone. Algunos muestran crédito restante; otros solo cabeceras de peticiones/tokens o un enlace a su panel. Actualizar el uso puede enviar una petición mínima y consumir una pequeña parte de la cuota.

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
