# Mantenimiento, copias y seguridad

La pestaña **Mantenimiento** contiene herramientas para copiar la configuración y limpiar medios obsoletos.

## Exportar configuración

La exportacion crea una copia portable con plantillas, reglas, proveedores, configuración multimedia, vocabulario y credenciales necesarias para la extensión.

Las credenciales se protegen mediante Windows Data Protection API (DPAPI) para el usuario actual. Esto evita el escaneo casual como texto plano, pero no es una caja fuerte portable. Una copia cifrada puede no descifrarse con otro usuario de Windows o en otro equipo.

Conserva los archivos de copia en privado aunque las credenciales estén protegidas.

## Importar configuración

Utiliza Importar después de reinstalar Playnite o para reproducir la misma configuración. Revisa endpoints, modelos, servidores locales y credenciales después de importar porque los servicios externos pueden cambiar.

## Limpieza de medios sustituidos

Cuando Metadata AI sustituye una portada, icono o fondo interno de Playnite, primero actualiza la referencia y solo elimina el fichero anterior si ningún otro juego lo utiliza.

El escaneo de mantenimiento busca imágenes sin referencias dentro del almacenamiento multimedia. Muestra el número de archivos y espacio recuperable antes de eliminar y solicita confirmación.

La limpieza evita deliberadamente borrar medios referenciados. Aun asi, conserva una copia de Playnite antes de una limpieza amplia si la biblioteca es valiosa.

## Almacenamiento de credenciales

- Las claves de IA y medios se guardan mediante la configuración de la extensión.
- Los secretos se protegen con DPAPI y no se dejan como texto legible.
- Los campos password ocultan su contenido en la interfaz.
- La extensión no puede convertir suscripciones de consumo en crédito de API.

## Privacidad

Los proveedores de IA en la nube reciben el contenido necesario del prompt, que puede incluir nombre del juego y metadatos actuales/oficiales seleccionados. Las fuentes multimedia reciben términos de búsqueda. LM Studio y Ollama mantienen la generación de IA local, aunque las fuentes multimedia externas activas siguen recibiendo búsquedas.
