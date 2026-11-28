[Українська](Runtime-API-25-Pathfinding) · [Русский](RU-Runtime-API-25-Pathfinding) · [English](EN-Runtime-API-25-Pathfinding) · [Deutsch](DE-Runtime-API-25-Pathfinding) · [Français](FR-Runtime-API-25-Pathfinding) · [Italiano](IT-Runtime-API-25-Pathfinding) · [Español](ES-Runtime-API-25-Pathfinding) · [繁體中文](ZH-TW-Runtime-API-25-Pathfinding) · [日本語](JA-Runtime-API-25-Pathfinding) · [한국어](KO-Runtime-API-25-Pathfinding)

# Tiempo de ejecución API — Búsqueda de ruta

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-movexy"></a>
### [UO.MoveXY](ES-UO-Topic-movement#uo-movexy)

[Movimiento](ES-UO-Topic-movement)

Mueve el personaje a X/Y con cinco parámetros requeridos y espera el resultado. Después de los cinco argumentos obligatorios se pueden pasar hasta ocho argumentos opcionales en el orden indicado.


<a id="api-uo-getscriptpath"></a>
### [UO.GetScriptPath](ES-UO-Topic-scripts-runtime#uo-getscriptpath)

[Scripts y tiempo de ejecución](ES-UO-Topic-scripts-runtime)

Lee la ruta del archivo fuente de inicio activo.


<a id="api-uo-setmulpath"></a>
### [UO.SetMulPath](ES-UO-Topic-profiles-configuration#uo-setmulpath)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Guarda la cadena de ruta mulPath en tiempo de ejecución.


<a id="api-uo-shardpath"></a>
### [UO.ShardPath](ES-UO-Topic-client-connection#uo-shardpath)

[Cliente y conexión](ES-UO-Topic-client-connection)

Lee la ruta del perfil actual.


<a id="api-uo-stealthpath"></a>
### [UO.ClientPath](ES-UO-Topic-profiles-configuration#uo-clientpath)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Devuelve el directorio de instalación/ejecutable del cliente.


<a id="api-uo-stealthprofilepath"></a>
### [UO.ClientProfilePath](ES-UO-Topic-profiles-configuration#uo-clientprofilepath)

[Perfiles y configuración](ES-UO-Topic-profiles-configuration)

Devuelve el directorio del perfil del cliente actual.


<a id="api-uo-track"></a>
### [UO.Track](ES-UO-Topic-skills#uo-track)

[Habilidades](ES-UO-Topic-skills)

Crea o elimina una flecha local a las coordenadas. Ayuda a marcar el lugar de regreso. No activa la habilidad de Rastreo, no busca criaturas y no mueve al personaje.

[UO.LimitMove](ES-API-UO-LimitMove) — Límite de distancia de movimiento. UO.LimitMove controla la distancia al destino: 2000 por defecto, cero sin límite. No hay límites ocultos de 4096 pasos/nodos o 10000 nodos. El trabajo se divide en partes cancelables. GetPathArray respeta el umbral de resistencia moveThroughNPC y moveOpenDoor.
