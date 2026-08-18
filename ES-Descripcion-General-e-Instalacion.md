# Descripción general e instalación

Metadata AI ayuda a mantener una biblioteca de Playnite coherente cuando sus juegos proceden de distintas tiendas, emuladores, launchers y entradas manuales. Puede normalizar descripciones y listados, traducir el contenido visible generado, completar campos concretos, crear nombres de ordenación y localizar portadas, iconos y fondos.

## Qué puede gestionar

- Descripciones HTML construidas con plantillas reutilizables.
- Géneros, etiquetas, características, categorías, desarrolladores, editores, clasificaciones por edad y regiones.
- Asignación de series y nombres de ordenación respaldados por datos estructurados de IGDB cuando están disponibles.
- Enlaces relevantes del juego.
- Portadas, iconos y fondos procedentes de varias fuentes.
- Procesamiento automático de juegos recién importados.
- Reglas independientes para omitir, rellenar vacíos, añadir o sobrescribir.
- Simulación de cambios, procedencia, historial, recuperación y auditoría de la biblioteca.

Metadata AI **no genera ilustraciones con IA**. Las portadas, iconos, fondos y logos transparentes opcionales se descargan desde las fuentes configuradas. Los logos se integran con Extra Metadata Loader; los tráileres, microtráilers y demás medios específicos del tema siguen siendo responsabilidad de esa extensión.

## Instalación desde Playnite

1. Abre Playnite.
2. Ve a **Complementos > Explorar**.
3. Busca **Metadata AI**.
4. Instala la extensión y reinicia Playnite si se solicita.

También puedes utilizar el enlace de instalación directa:

`playnite://playnite/installaddon/MetaDataIAPlugin_2f42c46c-9e3f-48cb-99b6-7f41f12d9b83`

## Instalación desde GitHub

1. Descarga el archivo `.pext` desde la [última versión](https://github.com/Naerian/playnite-nx-metadata-ia/releases/latest).
2. Abre el paquete descargado.
3. Confirma la instalación en Playnite.

## Antes del primer uso

El asistente inicial permite elegir un perfil seguro, idioma de salida, proveedor y campos activos sin modificar ningún juego. Las instalaciones existentes conservan su configuración y pueden volver a abrir el asistente desde **Avanzado > Mantenimiento**.

La configuración se organiza en **Resumen**, **IA**, **Plantillas**, **Fuentes**, **Media**, **Biblioteca**, **Avanzado** y **Acerca de**. Como mínimo, configura un proveedor en **IA**. La generación multimedia es independiente: activa las fuentes en **Fuentes** y los tipos que quieras utilizar en **Media**.

Comienza con un juego y utiliza **Previsualizar y elegir cambios de Metadata AI**. Muestra los valores actuales y propuestos sin escribirlos y permite aplicar solo los cambios seleccionados.

Siguiente: [Inicio rápido](ES-Inicio-Rapido)
