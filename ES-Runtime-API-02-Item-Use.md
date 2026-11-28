[Українська](Runtime-API-02-Item-Use) · [Русский](RU-Runtime-API-02-Item-Use) · [English](EN-Runtime-API-02-Item-Use) · [Deutsch](DE-Runtime-API-02-Item-Use) · [Français](FR-Runtime-API-02-Item-Use) · [Italiano](IT-Runtime-API-02-Item-Use) · [Español](ES-Runtime-API-02-Item-Use) · [繁體中文](ZH-TW-Runtime-API-02-Item-Use) · [日本語](JA-Runtime-API-02-Item-Use) · [한국어](KO-Runtime-API-02-Item-Use)

# Tiempo de ejecución API: uso de elementos

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-useitemonmobile"></a>
### [UO.UseItemOnMobile](ES-UO-Topic-items-Part-2#uo-useitemonmobile)

[Objetos](ES-UO-Topic-items)

Prepara el objetivo del personaje y usa el objeto.


<a id="api-uo-useobject"></a>
### [UO.UseObject](ES-UO-Topic-items-Part-2#uo-useobject)

[Objetos](ES-UO-Topic-items)

Solicita el uso de un objeto por serial. Llamadas de puente GameActions.DoubleClick; El artículo no se busca type.


<a id="api-uo-usetype"></a>
### [UO.UseType](ES-UO-Topic-items-Part-2#uo-usetype)

[Objetos](ES-UO-Topic-items)

Encuentra un elemento del graphic/type deseado y lo aplica. Por ejemplo, bebe una poción de una mochila, abre una mochila cercana o usa un artículo de un contenedor seleccionado. Este comando no busca ni mueve el personaje. Si un elemento requiere un alcance, el objetivo debe prepararse por separado.
