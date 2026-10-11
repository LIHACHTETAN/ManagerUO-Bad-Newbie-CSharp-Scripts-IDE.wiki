[Українська](Runtime-API-35-Trade-and-Vendors) · [Русский](RU-Runtime-API-35-Trade-and-Vendors) · [English](EN-Runtime-API-35-Trade-and-Vendors) · [Deutsch](DE-Runtime-API-35-Trade-and-Vendors) · [Français](FR-Runtime-API-35-Trade-and-Vendors) · [Italiano](IT-Runtime-API-35-Trade-and-Vendors) · [Español](ES-Runtime-API-35-Trade-and-Vendors) · [繁體中文](ZH-TW-Runtime-API-35-Trade-and-Vendors) · [日本語](JA-Runtime-API-35-Trade-and-Vendors) · [한국어](KO-Runtime-API-35-Trade-and-Vendors)

# Tiempo de ejecución API - Comercio y proveedores

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Cada equipo abre una tarjeta con firmas C#, parámetros y varios ejemplos independientes.

<a id="api-uo-canceltrade"></a>
### [UO.CancelTrade](ES-UO-Topic-trade#uo-canceltrade)

[Comercio](ES-UO-Topic-trade)

Cancela la ventana de intercambio con índice TradeNum de la lista de intercambios activos.

<a id="api-uo-clearshoplist"></a>
### [UO.ClearShopList](ES-UO-Topic-shops-vendors#uo-clearshoplist)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Borra el contenido guardado de la lista de productos de un proveedor.

<a id="api-uo-confirmtrade"></a>
### [UO.ConfirmTrade](ES-UO-Topic-trade#uo-confirmtrade)

[Comercio](ES-UO-Topic-trade)

Confirma un intercambio marcando la casilla de verificación de confirmación para el intercambio con índice TradeNum en la lista de intercambios activos.

<a id="api-uo-getshoplist"></a>
### [UO.GetShopList](ES-UO-Topic-shops-vendors#uo-getshoplist)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Devuelve el contenido de la lista de productos más reciente del proveedor como una matriz de cadenas.

<a id="api-uo-gettradecontainer"></a>
### [UO.GetTradeContainer](ES-UO-Topic-trade#uo-gettradecontainer)

[Comercio](ES-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gettradeopponent"></a>
### [UO.GetTradeOpponent](ES-UO-Topic-trade#uo-gettradeopponent)

[Comercio](ES-UO-Topic-trade)

Devuelve el número de serie (ID) del oponente en la ventana de intercambio seguro especificada.

<a id="api-uo-gettradeopponentname"></a>
### [UO.GetTradeOpponentName](ES-UO-Topic-trade#uo-gettradeopponentname)

[Comercio](ES-UO-Topic-trade)

Devuelve el nombre del oponente en la ventana de intercambio seguro especificada.

<a id="api-uo-istrade"></a>
### [UO.IsTrade](ES-UO-Topic-trade#uo-istrade)

[Comercio](ES-UO-Topic-trade)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-sendshopreply"></a>
### [UO.SendShopReply](ES-UO-Topic-shops-vendors#uo-sendshopreply)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Pasa la cadena de respuesta a la última ventana de la tienda abierta. Si no hay ventana de tienda, informa un error. La cadena debe coincidir con el contrato SendYokoShopReply de la ventana actual; Esta no es una réplica ordinaria de NPC.

<a id="api-uo-shop"></a>
### [UO.Shop](ES-UO-Topic-shops-vendors#uo-shop)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Abre el menú del editor de listas de compra y venta.

<a id="api-uo-tradecheck"></a>
### [UO.TradeCheck](ES-UO-Topic-trade#uo-tradecheck)

[Comercio](ES-UO-Topic-trade)

Devuelve el estado de "verificación" (aceptación) del participante en la ventana de negociación segura.

<a id="api-uo-tradecontainer"></a>
### [UO.TradeContainer](ES-UO-Topic-trade#uo-tradecontainer)

[Comercio](ES-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-tradecount"></a>
### [UO.TradeCount](ES-UO-Topic-trade#uo-tradecount)

[Comercio](ES-UO-Topic-trade)

Devuelve el número de ventanas de negociación seguras activas.

<a id="api-uo-tradename"></a>
### [UO.TradeName](ES-UO-Topic-trade#uo-tradename)

[Comercio](ES-UO-Topic-trade)

Devuelve el nombre de la otra parte de la ventana de intercambio activa en el índice de la ventana de 0. Estos son datos de la ventana del cliente, no una búsqueda de un personaje en el mundo.

<a id="api-uo-tradeopponent"></a>
### [UO.TradeOpponent](ES-UO-Topic-trade#uo-tradeopponent)

[Comercio](ES-UO-Topic-trade)

Devuelve serial del otro lado de la ventana de intercambio activa como una cadena hexadecimal. El argumento es el índice de la ventana activa de 0.

<a id="api-uo-vendormenu"></a>
### [UO.VendorMenu](ES-UO-Topic-shops-vendors#uo-vendormenu)

[Tiendas y vendedores](ES-UO-Topic-shops-vendors)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.
