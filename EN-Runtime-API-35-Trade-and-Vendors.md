[Українська](Runtime-API-35-Trade-and-Vendors) · [Русский](RU-Runtime-API-35-Trade-and-Vendors) · [English](EN-Runtime-API-35-Trade-and-Vendors) · [Deutsch](DE-Runtime-API-35-Trade-and-Vendors) · [Français](FR-Runtime-API-35-Trade-and-Vendors) · [Italiano](IT-Runtime-API-35-Trade-and-Vendors) · [Español](ES-Runtime-API-35-Trade-and-Vendors) · [繁體中文](ZH-TW-Runtime-API-35-Trade-and-Vendors) · [日本語](JA-Runtime-API-35-Trade-and-Vendors) · [한국어](KO-Runtime-API-35-Trade-and-Vendors)

# Runtime API - Trade and Vendors

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-canceltrade"></a>
### [UO.CancelTrade](EN-UO-Topic-trade#uo-canceltrade)

[Trade](EN-UO-Topic-trade)

Cancels the exchange window with index TradeNum from the list of active exchanges.

<a id="api-uo-clearshoplist"></a>
### [UO.ClearShopList](EN-UO-Topic-shops-vendors#uo-clearshoplist)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Clears the saved contents of a vendor's product list.

<a id="api-uo-confirmtrade"></a>
### [UO.ConfirmTrade](EN-UO-Topic-trade#uo-confirmtrade)

[Trade](EN-UO-Topic-trade)

Confirms an exchange by checking the confirmation checkbox for the exchange with index TradeNum in the list of active exchanges.

<a id="api-uo-getshoplist"></a>
### [UO.GetShopList](EN-UO-Topic-shops-vendors#uo-getshoplist)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Returns the contents of the vendor's latest product list as an array of strings.

<a id="api-uo-gettradecontainer"></a>
### [UO.GetTradeContainer](EN-UO-Topic-trade#uo-gettradecontainer)

[Trade](EN-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gettradeopponent"></a>
### [UO.GetTradeOpponent](EN-UO-Topic-trade#uo-gettradeopponent)

[Trade](EN-UO-Topic-trade)

Returns the serial number (ID) of the opponent in the specified secure exchange window.

<a id="api-uo-gettradeopponentname"></a>
### [UO.GetTradeOpponentName](EN-UO-Topic-trade#uo-gettradeopponentname)

[Trade](EN-UO-Topic-trade)

Returns the name of the opponent in the specified secure exchange window.

<a id="api-uo-istrade"></a>
### [UO.IsTrade](EN-UO-Topic-trade#uo-istrade)

[Trade](EN-UO-Topic-trade)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-sendshopreply"></a>
### [UO.SendShopReply](EN-UO-Topic-shops-vendors#uo-sendshopreply)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Passes the response string to the last opened store window. If there is no store window, it reports an error. The string must match the contract SendYokoShopReply of the current window; This is not an ordinary NPC replica.

<a id="api-uo-shop"></a>
### [UO.Shop](EN-UO-Topic-shops-vendors#uo-shop)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Opens the buy and sell list editor menu.

<a id="api-uo-tradecheck"></a>
### [UO.TradeCheck](EN-UO-Topic-trade#uo-tradecheck)

[Trade](EN-UO-Topic-trade)

Returns the "check" (acceptance) state of the participant in the safe trading window.

<a id="api-uo-tradecontainer"></a>
### [UO.TradeContainer](EN-UO-Topic-trade#uo-tradecontainer)

[Trade](EN-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-tradecount"></a>
### [UO.TradeCount](EN-UO-Topic-trade#uo-tradecount)

[Trade](EN-UO-Topic-trade)

Returns the number of active safe trading windows.

<a id="api-uo-tradename"></a>
### [UO.TradeName](EN-UO-Topic-trade#uo-tradename)

[Trade](EN-UO-Topic-trade)

Returns the name of the other party from the active exchange window at the window index from 0. This is client window data, not a search for a character in the world.

<a id="api-uo-tradeopponent"></a>
### [UO.TradeOpponent](EN-UO-Topic-trade#uo-tradeopponent)

[Trade](EN-UO-Topic-trade)

Returns serial of the other side of the active exchange window as a hex string. The argument is the index of the active window from 0.

<a id="api-uo-vendormenu"></a>
### [UO.VendorMenu](EN-UO-Topic-shops-vendors#uo-vendormenu)

[Shops & Vendors](EN-UO-Topic-shops-vendors)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.
