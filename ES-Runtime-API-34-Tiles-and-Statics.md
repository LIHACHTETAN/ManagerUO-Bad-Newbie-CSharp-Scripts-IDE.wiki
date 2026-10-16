[Українська](Runtime-API-34-Tiles-and-Statics) · [Русский](RU-Runtime-API-34-Tiles-and-Statics) · [English](EN-Runtime-API-34-Tiles-and-Statics) · [Deutsch](DE-Runtime-API-34-Tiles-and-Statics) · [Français](FR-Runtime-API-34-Tiles-and-Statics) · [Italiano](IT-Runtime-API-34-Tiles-and-Statics) · [Español](ES-Runtime-API-34-Tiles-and-Statics) · [繁體中文](ZH-TW-Runtime-API-34-Tiles-and-Statics) · [日本語](JA-Runtime-API-34-Tiles-and-Statics) · [한국어](KO-Runtime-API-34-Tiles-and-Statics)

# Tiempo de ejecución API: silencioso y estático

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-adduserstatic"></a>
### [UO.AddUserStatic](ES-UO-Topic-world-geometry#uo-adduserstatic)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Agrega una entrada estática personalizada al estado del script local. El graphic numérico se utiliza para la verificación de obstáculos locales mediante el buscador de ruta; el objeto no se crea en el servidor. Una llamada de dos argumentos con texto sin numerar conserva los valores heredados y no agrega estática al buscador de ruta.


<a id="api-uo-clearuserstatics"></a>
### [UO.ClearUserStatics](ES-UO-Topic-world-geometry#uo-clearuserstatics)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Elimina todas las entradas de tiempo de ejecución estáticas del usuario y los objetos del administrador estático local.


<a id="api-uo-getlandscapetile"></a>
### [UO.GetLandscapeTile](ES-UO-Topic-world-geometry#uo-getlandscapetile)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Lee la tierra de una celda de la tarjeta actual.


<a id="api-uo-getlandtileat"></a>
### [UO.GetLandTileAt](ES-UO-Topic-world-geometry#uo-getlandtileat)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Devuelve el registro de terreno extendido de la celda seleccionada.


<a id="api-uo-getlandtiledata"></a>
### [UO.GetLandTileData](ES-UO-Topic-world-geometry#uo-getlandtiledata)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Lee el registro de referencia terrestre extendido de Tiledata.


<a id="api-uo-getstaticart"></a>
### [UO.GetStaticArt](ES-UO-Topic-world-geometry#uo-getstaticart)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Obtiene una única imagen gráfica de los archivos gráficos de Ultima Online instalados y la devuelve a la memoria en formato BMP. Útil para comprobar los recursos del juego, los tamaños de los iconos, leer el color de los píxeles y comparar versiones coloreadas de un elemento. El comando en sí no abre una ventana, no guarda un archivo ni busca elementos en el mundo.


<a id="api-uo-getstatictileat"></a>
### [UO.GetStaticTileAt](ES-UO-Topic-world-geometry#uo-getstatictileat)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Devuelve un registro extendido de un único registro sobre el suelo de la celda seleccionada.


<a id="api-uo-getstatictiledata"></a>
### [UO.GetStaticTileData](ES-UO-Topic-world-geometry#uo-getstatictiledata)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Lee la entrada de referencia extendida estática graphic de Tiledata.


<a id="api-uo-getstatictiles"></a>
### [UO.GetStaticTiles](ES-UO-Topic-world-geometry#uo-getstatictiles)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Lee entradas sobre el suelo en una celda del mapa actual.


<a id="api-uo-gettileflags"></a>
### [UO.GetTileFlags](ES-UO-Topic-world-geometry#uo-gettileflags)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Lee la máscara de bits de propiedad graphic de la entrada de datos de mosaico.


<a id="api-uo-gettileheight"></a>
### [UO.GetTileHeight](ES-UO-Topic-world-geometry#uo-gettileheight)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Lee la altura graphic de la entrada de datos del mosaico.


<a id="api-uo-gettilename"></a>
### [UO.GetTileName](ES-UO-Topic-world-geometry#uo-gettilename)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Lee el nombre graphic de la entrada de datos del mosaico.


<a id="api-uo-gettilexym"></a>
### [UO.GetTileXYM](ES-UO-Topic-world-geometry#uo-gettilexym)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Lee el graphic ID coincidente de la cadena de objetos de la celda de la tarjeta de juego actualmente cargada.


<a id="api-uo-getuserstatic"></a>
### [UO.GetUserStatic](ES-UO-Topic-world-geometry#uo-getuserstatic)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Lee un registro estático de usuario guardado.


<a id="api-uo-getuserstatics"></a>
### [UO.GetUserStatics](ES-UO-Topic-world-geometry#uo-getuserstatics)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Lee el estado.UserStatics.


<a id="api-uo-infotile"></a>
### [UO.InfoTile](ES-UO-Topic-diagnostics-introspection#uo-infotile)

[Diagnóstico e introspección](ES-UO-Topic-diagnostics-introspection)

Sin argumentos, habilita la selección de un terreno o mosaico estático y revela información sobre el mosaico seleccionado. Un objeto o personaje no se considera tal mosaico. El formulario con coordenadas muestra información sobre la celda del mapa actual en el registro; sin selección interactiva, se utilizan las coordenadas del personaje.

<a id="api-uo-isminetile"></a>
### [UO.IsMineTile](ES-UO-Topic-world-geometry-Part-2#uo-isminetile)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Comprueba las características de una celda con los datos del mapa local.


<a id="api-uo-istreetile"></a>
### [UO.IsTreeTile](ES-UO-Topic-world-geometry-Part-2#uo-istreetile)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Comprueba las características de una celda con los datos del mapa local.


<a id="api-uo-iswatertile"></a>
### [UO.IsWaterTile](ES-UO-Topic-world-geometry-Part-2#uo-iswatertile)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Comprueba las características de una celda con los datos del mapa local.


<a id="api-uo-lasttile"></a>
### [UO.LastTile](ES-UO-Topic-targeting#uo-lasttile)

[Targeting](ES-UO-Topic-targeting)

Lee el último destino de mosaico guardado.


<a id="api-uo-privategettile"></a>
### [UO.PrivateGetTile](ES-UO-Topic-world-geometry-Part-2#uo-privategettile)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Busca el primer graphic en el rango dado en la celda local.


<a id="api-uo-readstaticsxy"></a>
### [UO.ReadStaticsXY](ES-UO-Topic-world-geometry-Part-2#uo-readstaticsxy)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Lee registros estáticos planos de la tarjeta actual en la celda.


<a id="api-uo-userstaticexists"></a>
### [UO.UserStaticExists](ES-UO-Topic-world-geometry-Part-2#uo-userstaticexists)

[Mundo y geometría](ES-UO-Topic-world-geometry)

Comprueba la presencia de ID en los registros estáticos del usuario.
