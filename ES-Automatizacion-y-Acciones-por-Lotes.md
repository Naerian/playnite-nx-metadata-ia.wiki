# Automatización y acciones por lotes

Metadata AI admite revisión de un juego, lotes de juegos seleccionados, la lista filtrada actual, acciones para campos individuales y procesamiento automático tras importar.

## Menú contextual del juego

Al hacer clic derecho sobre un juego puedes acceder a:

- Generar y revisar metadatos IA.
- Generar y aplicar metadatos IA.
- Acciones solo de metadatos o medios.
- Tipos de medio o campos concretos.

El modo revisión genera el resultado y abre el flujo de edición de Playnite con los valores propuestos. Los cambios no deben guardarse hasta aceptar la edición.

**Previsualizar y elegir cambios de Metadata AI** ofrece un flujo más detallado y no destructivo. Compara los valores actuales y propuestos campo por campo, muestra recomendaciones basadas en procedencia y confianza, y permite seleccionar por separado cambios de metadatos y medios. Las recomendaciones se calculan localmente y no sustituyen la revisión manual.

## Menú Extensiones

El menú **Extensiones > Metadata AI** incluye acciones para:

- Todos los juegos de la lista actual.
- Solo los juegos seleccionados.
- Descripciones, etiquetas, categorías, géneros, características, compañías, edad/regiones, enlaces, nombres de ordenación y medios.

La acción para todos solicita confirmación y se refiere a los juegos visibles en la lista. Los lotes grandes pueden tardar y consumir cuota del proveedor.

## Cancelación y errores

Los diálogos de progreso se pueden cancelar. La cancelación detiene nuevos trabajos de inmediato y cierra el diálogo aunque el proveedor aún esté respondiendo. Los juegos ya completados permanecen actualizados; el resumen diferencia cancelaciones de errores del proveedor o formato.

Los lotes de metadatos procesan **un juego detrás de otro**, de modo que las grafías ya guardadas en Playnite pueden reutilizarse en los siguientes. Si un proveedor gratuito agota cuota o se satura, Metadata AI puede probar el siguiente perfil habilitado y continuar el lote. Al terminar o cancelar, la ventana de progreso debe cerrarse sola; si el proveedor falla a mitad de camino, la ventana final enumera cada juego no modificado y su causa.

Cuando un lote se detiene, alcanza el límite del proveedor o no puede actualizar algunas entradas, esa ventana final sigue siendo legible (los motivos largos saltan de línea). Según la acción, pueden utilizarse **Reintentar pendientes**, **Copiar listado** o **Exportar listado** para revisarlos más tarde.

Las respuestas JSON del proveedor se transforman en explicaciones más breves. Un juego puede quedar sin cambios porque el modo de aplicación conservó el valor actual, no existía un resultado fiable, faltaban credenciales o un error anterior detuvo el resto del lote; estos casos se separan cuando es posible.

## Previsualizar y aplicar cambios seleccionados

La previsualización consulta al proveedor configurado y puede consumir cuota, pero no escribe nada. Aplicarla reutiliza los resultados generados sin realizar otra petición de IA. Para un solo juego se pueden cambiar los candidatos de portada, icono y fondo antes de aplicar.

Usa **Seleccionar recomendados**, **Seleccionar todo** o **No seleccionar nada** como punto de partida. Revisa los avisos por baja confianza, pérdida de información, descripciones más cortas, conflictos entre fuentes o sustitución de datos existentes.

## Importación de juegos nuevos

Activa **Procesar automáticamente juegos recién importados** en **Biblioteca > Importación**. Elige metadatos y medios por separado.

Durante la primera activación, Metadata AI registra la biblioteca actual como conocida. En actualizaciones posteriores compara los identificadores y procesa solo los juegos nuevos.

La importación automática de medios no pide aceptar cada portada, icono o fondo. Utiliza las reglas automáticas. Configura modos conservadores antes de activarla.

## Antes de un lote grande

1. Exporta la configuración actual de Metadata AI.
2. Haz una copia de la biblioteca de Playnite si los cambios son importantes.
3. Prueba varios juegos representativos de distintas fuentes.
4. Revisa las reglas de sobrescritura y adición.
5. Comprueba límites del proveedor y credenciales multimedia.

Después de aplicar cambios, **Avanzado > Mantenimiento > Historial de cambios y recuperación** registra las operaciones recientes de Metadata AI y permite restaurar juegos concretos o una operación completa. La restauración puede sobrescribir modificaciones manuales posteriores en los mismos campos, por lo que conviene revisar primero los campos afectados.
