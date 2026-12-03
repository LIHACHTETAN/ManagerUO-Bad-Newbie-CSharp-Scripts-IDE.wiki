[Українська](UO-API-by-Topic) · [Русский](RU-UO-API-by-Topic) · [English](EN-UO-API-by-Topic) · [Deutsch](DE-UO-API-by-Topic) · [Français](FR-UO-API-by-Topic) · [Italiano](IT-UO-API-by-Topic) · [Español](ES-UO-API-by-Topic) · [繁體中文](ZH-TW-UO-API-by-Topic) · [日本語](JA-UO-API-by-Topic) · [한국어](KO-UO-API-by-Topic)

# UO API por tema

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Elige un tema según lo que quieras hacer. La página de cada comando describe sus parámetros, su valor de retorno y ofrece ejemplos.

[Llamadas del motor y funciones internas](ES-Runtime-Call-Flow)

[Cuándo usar los comandos UO](ES-API-When-to-Use)

<!-- UO-TOPIC-NAV -->

- [Personajes, equipo y criaturas](#uo-task-character)
- [Objetos, contenedores e intercambios](#uo-task-items)
- [Movimiento, mapas y mundo](#uo-task-movement)
- [Objetivos, combate y magia](#uo-task-targeting)
- [Comunicación y diario](#uo-task-journal)
- [Interfaz y controles del cliente](#uo-task-client-ui)
- [Sesiones, perfiles y scripts](#uo-task-client-connection)
- [Datos, integraciones y diagnóstico](#uo-task-http)

<a name="uo-task-character"></a>

## Personajes, equipo y criaturas

| Sección | Destino |
| --- | --- |
| [Personaje](ES-UO-Topic-character) | El estado de tu personaje, características, resistencias y equipamiento. Para una entidad específica, use la sobrecarga serial si está en la tarjeta de comando. [UO.Equipt](ES-UO-Topic-character#uo-equipt-integer). |
| [Personajes y criaturas](ES-UO-Topic-mobiles) | Personajes, NPC, monstruos y mascotas ya conocidos por el cliente. Serial define una criatura específica, body/type sus gráficos; estos son significados diferentes. [UO.IsNPC](ES-UO-Topic-mobiles#uo-isnpc-explicit). |
| [Mejoras y efectos](ES-UO-Topic-buffs-effects) | Panel de verificación de efectos y estado. Una verificación de estado negativa no significa que todos los efectos posibles estén ausentes. |
| [Habilidades](ES-UO-Topic-skills) | Aplicar habilidades, leer valores y gestionar bloqueos de habilidades. El nombre de la habilidad y la disponibilidad de la acción dependen de los datos soportados por el cliente/servidor. |

<a name="uo-task-items"></a>

## Objetos, contenedores e intercambios

| Sección | Destino |
| --- | --- |
| [Objetos](ES-UO-Topic-items) | Propiedades, uso y transferencia de objetos. Serie selecciona un artículo específico; type/graphic selecciona la vista. La transferencia de unidades de pila y la cantidad de artículos transferidos tienen diferentes parámetros. |
| [Contenedores](ES-UO-Topic-containers) | Lea el contenido, abra y seleccione el contenedor de destino. Un contenedor cerrado o aún no cargado no proporciona al cliente una lista completa de artículos. |
| [Buscar](ES-UO-Topic-search) | Seleccionar un área de búsqueda y filtros, procesar el resultado, lista de elementos encontrados y excepciones. Verifique el valor "no encontrado" en la tarjeta de comando: serial, cantidad y lista: resultados diferentes. |
| [Tiendas y vendedores](ES-UO-Topic-shops-vendors) | Compra, venta, listados de tiendas, retrasos y precios comerciales personales. AllPrice y MassPriceMove usan el type del elemento donde se especifica en sus opciones. |
| [Comercio](ES-UO-Topic-trade) | Ventana de intercambio seguro entre jugadores: participante, contenedor, estado, confirmación y cancelación. |

<a name="uo-task-movement"></a>

## Movimiento, mapas y mundo

| Sección | Destino |
| --- | --- |
| [Movimiento](ES-UO-Topic-movement) | Movimiento de personajes, construcción de caminos, puertas, obstáculos y retrasos de pasos. Los comandos para mover cosas se encuentran en Elementos → Moving Elementos. [UO.LimitMove](ES-API-UO-LimitMove) — Límite de distancia de movimiento. |
| [Mundo y geometría](ES-UO-Topic-world-geometry) | Coordenadas, distancias, línea de visión, capacidad para cruzar el país y datos de mapas. Obtener una ruta se describe por separado en Movimiento. |
| [Multis y Casas](ES-UO-Topic-multis-houses) | Objetos compuestos del mundo: casas y otros objetos múltiples, sus partes y posición en el mapa. |
| [Barcos](ES-UO-Topic-boats) | Controlar el movimiento y parada de la embarcación; La disponibilidad del equipo está determinada por el barco y el servidor actual. |

<a name="uo-task-targeting"></a>

## Objetivos, combate y magia

| Sección | Destino |
| --- | --- |
| [Targeting](ES-UO-Topic-targeting) | Respuesta manual con cursor de destino y respuesta preestablecida WaitTarget. Establecer una meta esperada y realizar una acción son operaciones separadas. |
| [Combate](ES-UO-Topic-combat) | Ataque, modo de combate, habilidades con armas y curación con vendajes. La solicitud del cliente y la acción realizada por el servidor son diferentes. |
| [Magia](ES-UO-Topic-magic) | Hechizos, habilidades y movimiento con magia. Para una acción específica, establezca el objetivo con anticipación y verifique las condiciones de la aplicación. |
| [Misiones y virtudes](ES-UO-Topic-quests-virtues) | Solicitudes generales de clientes sobre misiones y virtudes. Las misiones del servidor Age of Power se describen en una sección separada de la Wiki. |

<a name="uo-task-journal"></a>

## Comunicación y diario

| Sección | Destino |
| --- | --- |
| [Journal](ES-UO-Topic-journal) | Busque y espere mensajes, índices de líneas, hora, color y autor serial. Separe las líneas de registro antiguas del mensaje que espera después de la acción. |
| [Voz y chat](ES-UO-Topic-speech-chat) | Discurso de personajes, emociones, canales de chat y filtros. La impresión de mensajes locales en el cliente se encuentra en Cliente UI. |
| [Grupo](ES-UO-Topic-party) | Invitaciones de grupo, miembros, salidas y mensajes. Estas transacciones difieren del discurso general y del intercambio comercial. |
| [Libros](ES-UO-Topic-books) | Lectura y edición de libros de juegos: título, páginas y texto. Consulte la tarjeta para conocer los números de página válidos y el efecto de grabación. |

<a name="uo-task-client-ui"></a>

## Interfaz y controles del cliente

| Sección | Destino |
| --- | --- |
| [Cliente UI](ES-UO-Topic-client-ui) | Muestra mensajes, ventanas de servicio, muestra objetos y abre IDE. Estos pasos no reemplazan el envío de voz al servidor. |
| [Ventanas Gump](ES-UO-Topic-gumps) | Leer ventanas del servidor y enviar respuestas: botones, casillas de verificación, botones de opción y campos. La ventana ID, el propietario de serial y el índice de ventana abierta no son intercambiables. |
| [Menús y menús contextuales](ES-UO-Topic-menus-context-menus) | Menús antiguos, menús contextuales y entrada de texto. Estos son mecanismos separados; tome el número de elemento de la respuesta del menú deseado. |
| [Ratón y teclado](ES-UO-Topic-mouse-keyboard) | Entrada de ratón y teclado. Las coordenadas de la pantalla, las celdas del mundo y las coordenadas dentro de un gump tienen significados diferentes. |
| [Sound y entorno visual](ES-UO-Topic-sound-visual-environment) | Sonidos, iluminación, efectos de temporada y clima del cliente. |

<a name="uo-task-client-connection"></a>

## Sesiones, perfiles y scripts

| Sección | Destino |
| --- | --- |
| [Cliente y Conexión](ES-UO-Topic-client-connection) | Conexión, estado de entrada mundial, latencia, dirección del servidor y lista de caracteres. |
| [Proxy](ES-UO-Topic-proxy) | Nombres compatibles API para proxies. La mera presencia de un nombre en el registro no justifica el apoyo al transporte: las restricciones reales están indicadas en cada tarjeta. |
| [Perfiles y configuración](ES-UO-Topic-profiles-configuration) | Perfiles, configuración de guardado, valores globales y teclas de acceso rápido. El valor de tiempo de ejecución global y la variable de procedimiento local tienen duraciones diferentes. [UO.GetGlobalShared](ES-API-UO-GetGlobalShared) · [UO.SetGlobalShared](ES-API-UO-SetGlobalShared). |
| [Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime) | Iniciar, pausar, detener scripts y procedimientos, información de instancia, eventos y esperar. Terminate y StopScript operan en diferentes niveles de ejecución. |
| [Grabar/Reproducir](ES-UO-Topic-record-playback) | Registre y repita las acciones admitidas. La composición de las restricciones de grabación y reproducción está determinada por la implementación de los comandos. |

<a name="uo-task-http"></a>

## Datos, integraciones y diagnóstico

| Sección | Destino |
| --- | --- |
| [HTTP](ES-UO-Topic-http) | HTTP-consultas y lectura de la respuesta. El código de estado, el encabezado y el cuerpo de la respuesta son datos separados. [UO.Messenger](ES-UO-Topic-http#uo-messenger) - mensajes de texto en Telegram, Discord y Viber. |
| [Archivos/JSON/Datos](ES-UO-Topic-files-json-data) | Archivos, matrices y colecciones JSON, C# y ayudantes UO compatibles. Las funciones integradas C# se escriben sin UO. |
| [Conversión y compatibilidad](ES-UO-Topic-conversion-compatibility) | Convierte números, serial y formatos de secuencias de comandos heredados. Un nombre compatible puede tener restricciones o una operación explícitamente prohibida; esto se indica en la tarjeta. |
| [Localización](ES-UO-Topic-localization) | Recuperar texto cliloc localizado e información de codificación. Los nombres de los comandos API no se traducen al cambiar el idioma. |
| [Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection) | Inspección de objetos, tejas y gomas, comprobando nombres, parámetros y firmas API. La presencia de una firma no confirma la posibilidad de una acción del juego en el estado actual. [Info / Hide / Mount / Global](ES-Information-and-Shared-Globals). |

<!-- EXECUTION-OWNERSHIP -->

## Estado de ejecución y ajustes del juego

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

La casilla gráfica C# IDE controla el editor, no la ejecución del motor. El permiso explícito del módulo de sesión en Manager es un control separado.

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)
