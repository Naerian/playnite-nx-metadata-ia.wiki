# Inicio rápido

Esta configuración pretende ofrecer buenos resultados sin sobrescribir de forma agresiva una biblioteca existente.

## 1. Configura el proveedor de IA

1. Abre **Complementos > Configuración de extensiones > Metadata AI > IA**.
2. Selecciona un proveedor.
3. Pulsa **Aplicar proveedor** para cargar su endpoint y modelo recomendados.
4. Abre la página del proveedor, crea una API key si es necesaria y pegala en **API key**.
5. Selecciona el idioma de salida.
6. Activa el contexto de tiendas oficiales si quieres que la IA normalice material factual.
7. Prueba el proveedor y guarda la configuración.

Para un servicio gratuito en la nube, empieza con Groq o Gemini. Para uso privado y local sin cuotas externas, utiliza LM Studio u Ollama.

## 2. Elige una plantilla de descripción

Abre **Plantillas**, selecciona una plantilla guardada y adáptala mediante los tokens disponibles. Playnite admite descripciones HTML, por ejemplo:

```html
<p>{synopsis}</p>
{features}
```

Si solo quieres una descripción, una sinopsis larga suele ser más clara que combinar varios tokens de resumen parecidos.

## 3. Revisa el comportamiento de los campos

Abre **Campos** y decide que debe ocurrir en cada campo:

- **Omitir**: no generar ni aplicar el campo.
- **Solo si está vacío**: conservar el valor existente.
- **Añadir sin borrar**: mantener el listado actual y agregar términos normalizados.
- **Sobrescribir**: sustituir el contenido actual.

Limita desarrolladores y editores a uno salvo que quieras incluir colaboradores o empresas secundarias. Activa el modo estricto de compañías, edad y región para reducir valores dudosos.

## 4. Prueba con un juego

Haz clic derecho sobre un juego y elige **Metadata AI > Generar y revisar metadatos IA**. Revisa la información generada en el flujo de edición de Playnite antes de guardarla.

Utiliza **Generar y aplicar metadatos IA** cuando ya estes conforme con las reglas.

## 5. Configura los medios por separado

En **Media**, activa portadas, iconos y fondos de forma independiente. Habilita las fuentes que quieras y organiza una prioridad distinta para cada tipo de medio.

Con un solo juego, Metadata AI muestra un selector de candidatos. Con varios juegos, elige automáticamente el mejor resultado válido según la fuente, coincidencia, formato, resolución, recorte y calidad.

## Configuración inicial recomendada

- Contexto oficial: activado.
- Modo estricto para compañías, edad y región: activado.
- Desarrolladores: máximo 1, solo si está vacío.
- Editores: máximo 1, solo si está vacío.
- Etiquetas: entre 8 y 10, añadir.
- Características: entre 6 y 8, añadir.
- Categorías: añadir y preferir valores existentes.
- Regiones: desactivadas salvo que sean necesarias.
- Clasificación por edad: desactivada o estricta/solo si está vacía.
