# Inicio rápido

Esta configuración pretende ofrecer buenos resultados sin sobrescribir de forma agresiva una biblioteca existente.

En una instalación nueva, el asistente ofrece perfiles iniciales seguros. Finalizarlo solo guarda ajustes; nunca modifica juegos. Puede abrirse de nuevo desde **Avanzado > Mantenimiento**.

## 1. Configura el proveedor de IA

1. Abre **Complementos > Configuración de extensiones > Metadata AI > IA**.
2. Selecciona un proveedor.
3. Pulsa **Aplicar proveedor** para cargar su endpoint y modelo recomendados. Aplicar el mismo proveedor conserva un modelo personalizado; cambiar de proveedor selecciona un valor compatible.
4. Abre la página del proveedor, crea una API key si es necesaria y pégala en **API key**.
5. Elige un modelo en la lista editable. Usa **Actualizar modelos** si ha cambiado la cuenta o el servidor local; un valor escrito manualmente se conserva aunque el proveedor no lo devuelva.
6. Selecciona el idioma de salida.
7. Activa el contexto de tiendas oficiales si quieres que la IA normalice material factual.
8. Prueba el proveedor y guarda la configuración.

Para un servicio gratuito en la nube, empieza con Groq o Gemini. Para uso privado y local sin cuotas externas, utiliza LM Studio u Ollama.

## 2. Elige una plantilla de descripción

Abre **Plantillas**, selecciona una plantilla guardada y adáptala mediante los tokens disponibles. La tabla de tokens incluye un botón **Copiar** en cada fila. Las filas indexadas copian `{feature_1}` o `{similar_game_1}`; añade `{feature_2}`, `{similar_game_2}`, etc. según necesites. Puedes crear, duplicar, renombrar, eliminar o restaurar plantillas; el badge indica si son predeterminadas, modificadas o personalizadas. Playnite admite descripciones HTML, por ejemplo:

```html
<p>{synopsis}</p>
{features}
```

Si solo quieres una descripción, una sinopsis larga suele ser más clara que combinar varios tokens de resumen parecidos. Después de cambiar una plantilla, pon **Descripción** en **Sobrescribir** (o borra el texto actual) si el campo está en **Solo si está vacío**; si no, Playnite conserva la descripción existente.

## 3. Revisa el comportamiento de los campos

Abre **Biblioteca > Campos** y decide qué debe ocurrir en cada campo. **Establecer todos los campos** permite aplicar primero un mismo modo a todas las filas y ajustar después las excepciones:

- **Omitir**: no generar ni aplicar el campo.
- **Solo si está vacío**: conservar el valor existente.
- **Añadir sin borrar**: mantener el listado actual y agregar términos normalizados.
- **Sobrescribir**: sustituir el contenido actual.

Limita desarrolladores y editores a uno salvo que quieras incluir colaboradores o empresas secundarias. Activa el modo estricto de compañías, edad y región para reducir valores dudosos.

## 4. Prueba con un juego

Haz clic derecho sobre un juego y elige **Metadata AI > Previsualizar y elegir cambios de Metadata AI**. La vista marca los cambios como recomendados, para revisar o más seguros de conservar, pero la decisión final siempre es tuya. Para un juego también permite previsualizar portada, icono y fondo.

La previsualización puede consumir cuota del proveedor, pero no escribe en la biblioteca. Al aplicar se reutiliza el resultado generado sin consultar de nuevo al proveedor.

## 5. Configura los medios por separado

En **Media**, activa portadas, iconos y fondos de forma independiente. Configura credenciales y pruebas en la pestaña superior **Fuentes**, modos y formatos en **Media > Descargas**, y reglas de selección en **Media > Calidad**. Usa **Buscar todos los medios** para cubrir en una sola acción todos los tipos activos.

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
