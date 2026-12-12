[Українська](Bad-Newbie-Features) · [Русский](RU-Bad-Newbie-Features) · [English](EN-Bad-Newbie-Features) · [Deutsch](DE-Bad-Newbie-Features) · [Français](FR-Bad-Newbie-Features) · [Italiano](IT-Bad-Newbie-Features) · [Español](ES-Bad-Newbie-Features) · [繁體中文](ZH-TW-Bad-Newbie-Features) · [日本語](JA-Bad-Newbie-Features) · [한국어](KO-Bad-Newbie-Features)

# BadNewbie: descripción general de funciones




La sección **Opciones → BadNewbie** combina configuraciones avanzadas para la interfaz, visualización mundial, movimiento y automatización. Los cambios se aplican a través de **Aplicar** y se guardan en el perfil.

## Accesos directos de los libros de habilidades

Arrastra con el botón izquierdo un icono que se pueda usar desde el libro de hechizos, el libro de habilidades de combate o el libro de habilidades raciales. El acceso directo separado sigue al puntero. Suelta el botón para colocarlo.

Para mover el libro, arrastra el marco o mantén pulsada la tecla `Alt` mientras arrastras. Si tu perfil exige `Alt` para mover ventanas, pulsa esa tecla también al arrastrar el marco.

## Movimiento y visibilidad

- ignorar el control de resistencia;
- rango de visibilidad en mosaicos;
- línea territorial con radio, espesor y color variables;
- evitación automática de obstáculos;
- un suministro de celdas adicionales para calcular el recorrido `1–5`.

<!-- CLIENT-AUTO-CLOSE-DOORS -->
## Cierre automático de puertas

En **Options → BadNewbie → Movimiento y visibilidad**, activa **Close doors behind me** y fija **Close-door delay (ms)** de 0 a 5.000 ms. El cliente realiza un seguimiento de las puertas que abre durante el movimiento y envía la solicitud de cierre después de que el personaje sale del umbral. Espera a que el servidor indique que la puerta está abierta y tiene en cuenta que la hoja abierta puede ocupar otra casilla. Si el personaje se aleja demasiado, puede omitirse el cierre. El retardo predeterminado es de 0 ms.

Para el movimiento mediante scripts, consulta [UO.AutoCloseDoors](ES-UO-Topic-gameplay-settings#uo-autoclosedoors) y [UO.AutoCloseDoorDelayMs](ES-UO-Topic-gameplay-settings#uo-autoclosedoordelayms).

**Implementación** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/OptionsGump.cs:3595` · `Project_Full/src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs:453` · `Project_Full/src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs:604`

## Indicadores de reparto

- configuraciones separadas para tu personaje;
- configuraciones separadas para otros jugadores;
- configuraciones separadas para NPC y monstruos;
- posición izquierda, derecha, arriba o abajo;
- `0–200` longitud de píxel y grosor ajustable;
- color, fuente y tamaño de firma separados;
- Horarios para círculos de Magery y escuelas adicionales.

## Tipografía

Puede configurar de forma independiente la fuente, el tamaño y el color de los grupos de texto de la interfaz, diario, chat, mundo, nombres, daños, información sobre herramientas y castas. Los `.ttf`/`.otf` personalizados se cargan desde `Fonts`.

## Mundo flotante

La tarjeta flotante puede mostrar el nombre del servidor, título local, serial, graphic/body, hue, cantidad, coordenadas, contenedor, capa y propiedades de objeto disponibles. Retraso, diseño, fondo, transparencia y texto ajustables.

## Info Barra

Se admiten los parámetros del juego de personajes 25. Las celdas se miden por contenido, se separan mediante delimitadores y se ajustan a medida que disminuye el ancho. Para las armas, se muestra el rango de daño disponible; si no hay datos disponibles, se utiliza `N/A` en lugar de un valor ficticio.

## Automatización de artículos.

- AutoLoot;
- AutoBuy;
- AutoSell;
- reglas para graphic, hue, cantidad, precio y nombre;
- seleccionar un objeto a través del objetivo del juego.

## Configuraciones experimentales

Guardar indicadores se realiza a través de **Aplicar**. Este grupo también incluye la gestión de teclas de acceso rápido estándar, apertura automática de puertas, clic en movimiento automático y otras funciones adicionales del cliente.

Más detalles:

- [Fuentes y colores](ES-Typography-and-Fonts)
- [Tarjetas flotantes y barra Info](ES-Hover-Cards-and-Info-Bar)
- [Indicadores de lanzamiento y movimiento](ES-Cast-Indicators-and-Movement)
- [Configuración y perfiles](ES-Settings-and-Profiles)

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [API](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes)

## Indicadores de vendas y pociones

Abre Options → BadNewbie → Indicadores de vendas y pociones para activarlos y elegir colores y duraciones. La posición común se configura arriba en Indicadores de lanzamiento → Posición de mi indicador: izquierda, derecha, arriba o abajo. La longitud 0 oculta todas las barras. Las barras activas y sus etiquetas quedan separadas.

La venda inicia la estimación de curación tras seleccionar al paciente. La poción muestra el uso durante el tiempo configurado. Ambas funcionan sin un hechizo activo. Manager guarda los mismos ajustes BadNewbie para el perfil seleccionado.

<!-- CLIENT-ACTION-INDICATOR-LIMITS -->
Cada control admite entre 100 y 20.000 ms. En un perfil nuevo, la duración predeterminada es de 6.000 ms para vendas y de 1.000 ms para pociones. Estos ajustes controlan la duración de las barras. El servidor determina el tiempo de curación y reutilización.

**Implementación** `Project_Full/src/ClassicUO.Client/Game/Constants.cs:89` · `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs:452` · `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/OptionsGump.cs:3759`

## Casas de jugadores en el mapa

Activa Loaded house footprints en el menú del mapa del cliente, o Casas cargadas en Manager. Los contornos de casas normales y personalizadas recibidas del servidor incluyen huecos interiores y cambios de forma. Los dos mapas comparten estos datos.

Las casas lejanas que el servidor aún no ha enviado son desconocidas. La conexión EnhancedMap intercambia datos compatibles de los participantes; no descarga automáticamente todas las casas del mundo.
