# Automatización y acciones por lotes

Metadata AI admite revisión de un juego, lotes de juegos seleccionados, la lista filtrada actual, acciones para campos individuales y procesamiento automático tras importar.

## Menu contextual del juego

Al hacer clic derecho sobre un juego puedes acceder a:

- Generar y revisar metadatos IA.
- Generar y aplicar metadatos IA.
- Acciones solo de metadatos o medios.
- Tipos de medio o campos concretos.

El modo revisión genera el resultado y abre el flujo de edición de Playnite con los valores propuestos. Los cambios no deben guardarse hasta aceptar la edición.

## Menu Extensiones

El menú **Extensiones > Metadata AI** incluye acciones para:

- Todos los juegos de la lista actual.
- Solo los juegos seleccionados.
- Descripciones, etiquetas, categorías, géneros, características, compañías, edad/regiones, enlaces, nombres de ordenación y medios.

La acción para todos solicita confirmación y se refiere a los juegos visibles en la lista. Los lotes grandes pueden tardar y consumir cuota del proveedor.

## Cancelacion y errores

Los diálogos de progreso se pueden cancelar. La cancelación detiene nuevos trabajos y no debe abrir después el selector manual. Los juegos ya completados permanecen actualizados; el resumen diferencia cancelaciones de errores del proveedor o formato.

Los errores de varios juegos aparecen separados en una ventana desplazable y adaptada al tema. Las respuestas JSON del proveedor se transforman en explicaciones más breves.

## Importacion de juegos nuevos

Activa **Procesar automáticamente juegos recién importados** en la pestaña Importación. Elige metadatos y medios por separado.

Durante la primera activacion, Metadata AI registra la biblioteca actual como conocida. En actualizaciones posteriores compara los identificadores y procesa solo los juegos nuevos.

La importación automática de medios no pide aceptar cada portada, icono o fondo. Utiliza las reglas automáticas. Configura modos conservadores antes de activarla.

## Antes de un lote grande

1. Exporta la configuración actual de Metadata AI.
2. Haz una copia de la biblioteca de Playnite si los cambios son importantes.
3. Prueba varios juegos representativos de distintas fuentes.
4. Revisa las reglas de sobrescritura y adición.
5. Comprueba límites del proveedor y credenciales multimedia.
