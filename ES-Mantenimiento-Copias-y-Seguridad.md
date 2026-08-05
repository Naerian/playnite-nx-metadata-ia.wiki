# Mantenimiento, copias y seguridad

**Avanzado > Mantenimiento** contiene el asistente inicial, copia de configuración, limpieza de medios obsoletos, auditoría, diagnóstico y recuperación de cambios. Estas herramientas siguen disponibles aunque las opciones de configuración avanzada estén desactivadas.

## Asistente de configuración

Vuelve a abrir el asistente guiado para elegir un perfil seguro, proveedor, idioma de salida y campos activos. Al finalizar solo guarda ajustes y nunca modifica juegos. Las instalaciones existentes no se restablecen automáticamente.

## Exportar configuración

La exportación crea una copia portátil con plantillas, reglas, proveedores, configuración multimedia, vocabulario y credenciales necesarias para la extensión.

Las credenciales se protegen mediante Windows Data Protection API (DPAPI) para el usuario actual. Esto evita el escaneo casual como texto plano, pero no es una caja fuerte portátil. Una copia cifrada puede no descifrarse con otro usuario de Windows o en otro equipo.

Conserva los archivos de copia en privado aunque las credenciales estén protegidas.

## Importar configuración

Utiliza Importar después de reinstalar Playnite o para reproducir la misma configuración. Revisa endpoints, modelos, servidores locales y credenciales después de importar porque los servicios externos pueden cambiar.

## Limpieza de medios sustituidos

Cuando Metadata AI sustituye una portada, icono o fondo interno de Playnite, primero actualiza la referencia y solo elimina el fichero anterior si ningún otro juego lo utiliza.

El escaneo de mantenimiento busca imágenes sin referencias dentro del almacenamiento multimedia. Muestra el número de archivos y espacio recuperable antes de eliminar y solicita confirmación.

La limpieza evita deliberadamente borrar medios referenciados. Aun así, conserva una copia de Playnite antes de una limpieza amplia si la biblioteca es valiosa.

## Auditoría y reparación selectiva

La auditoría analiza la biblioteca actual, los juegos seleccionados o un solo juego para encontrar campos activos vacíos, referencias multimedia rotas, imágenes ilegibles, recursos casi vacíos y baja resolución. Distingue problemas reparables de avisos informativos que requieren revisión.

Selecciona un problema para consultar su fuente y detalles. Los metadatos pueden regenerarse cuando existe un valor fiable. La reparación multimedia solo sustituye una imagen si encuentra un candidato válido claramente mejor. Protege los medios importantes para que sigan apareciendo en el informe sin permitir su sustitución automática.

## Diagnóstico

**Exportar diagnóstico** crea un informe de texto con la versión, ruta de Playnite, fuentes activas y ajustes relevantes. Las API keys y secretos se omiten intencionadamente. Antes de adjuntarlo a un informe público o privado, revisa las rutas o datos de biblioteca que consideres sensibles.

## Historial de cambios y recuperación

Metadata AI registra las últimas 20 operaciones con juegos afectados, campos modificados, procedencia y copias multimedia cuando son necesarias. Puede abrirse el historial completo, el de los juegos seleccionados o el de un juego desde su menú contextual.

Una operación o juego puede restaurarse a su estado anterior de Metadata AI. La recuperación puede sobrescribir ediciones manuales posteriores en los mismos campos. Borrar el historial también elimina sus copias multimedia de recuperación y no se puede deshacer.

## Almacenamiento de credenciales

- Las claves de IA y medios se guardan mediante la configuración de la extensión.
- Los secretos se protegen con DPAPI y no se dejan como texto legible.
- Los campos password ocultan su contenido en la interfaz.
- La extensión no puede convertir suscripciones de consumo en crédito de API.
- Los diagnósticos y logs normales omiten API keys y secretos.

## Privacidad

Los proveedores de IA en la nube reciben el contenido necesario del prompt, que puede incluir nombre del juego y metadatos actuales/oficiales seleccionados. Las fuentes multimedia reciben términos de búsqueda. LM Studio y Ollama mantienen la generación de IA local, aunque las fuentes multimedia externas activas siguen recibiendo búsquedas.
