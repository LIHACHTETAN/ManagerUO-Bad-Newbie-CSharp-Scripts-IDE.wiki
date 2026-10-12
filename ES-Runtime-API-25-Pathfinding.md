[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# Tiempo de ejecución API — Búsqueda de ruta

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](ES-UO-Topic-scripts-runtime#uo-getscriptpath)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Devuelve la ruta completa al archivo de script con índice ScriptIndex.

<a id="api-uo-newmovexy"></a>
### [UO.NewMoveXY](ES-UO-Topic-movement-Part-2#uo-newmovexy)

[Movimiento](ES-UO-Topic-movement)

Utiliza la misma búsqueda A* que MoveXY y devuelve 1 solo cuando se alcanza un punto dentro de la tolerancia especificada. Opcional StepCallback - una cadena con el nombre del procedimiento/función o 0; Se llama después de que las coordenadas realmente han cambiado, al regresar 0 se detiene el movimiento. Parámetros adicionales: tiempo de espera en ms, maxSteps, maxDistance (0 - sin limitación adicional), AccuracyZ (predeterminado 255), avoidMobiles y openDoors (si se omite, se aplican las configuraciones de tiempo de ejecución), stopOnStuck (predeterminado 0). La tolerancia XY se limita a 0–20, Z a 0–255.

<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](ES-UO-Topic-profiles-configuration#uo-setmulpath)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Almacena la cadena mulPath en este estado de ejecución. Este campo no se utiliza para alternar datos del juego: el comando no recarga MUL ni cambia la configuración.json. Configura la ruta al juego a través de la configuración del cliente.

<a id="api-uo-shardpath"></a>
### [UO.ShardPath](ES-UO-Topic-client-connection#uo-shardpath)

[Cliente y conexión](ES-UO-Topic-client-connection)

Devuelve la ruta del sistema de archivos al directorio de datos de la aplicación para el fragmento.

<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](ES-UO-Topic-profiles-configuration#uo-clientpath)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Un nombre compatible para la ruta de instalación del cliente ClassicUO actual (puente.ClientPath). La ruta se lee del cliente actual.

<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](ES-UO-Topic-profiles-configuration#uo-clientprofilepath)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Un nombre compatible para el directorio del perfil ClassicUO actual (puente.CurrentProfilePath). La ruta hace referencia al perfil ClassicUO activo.

<a id="api-uo-track"></a>
### [UO.Track](ES-UO-Topic-skills#uo-track)

[Habilidades](ES-UO-Topic-skills)

Incluye una Flecha de Búsqueda en el cliente en las coordenadas especificadas.
