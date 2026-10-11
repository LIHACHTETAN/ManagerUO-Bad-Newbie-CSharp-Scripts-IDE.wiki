[Українська](Runtime-API-35-Trade-and-Vendors) · [Русский](RU-Runtime-API-35-Trade-and-Vendors) · [English](EN-Runtime-API-35-Trade-and-Vendors) · [Deutsch](DE-Runtime-API-35-Trade-and-Vendors) · [Français](FR-Runtime-API-35-Trade-and-Vendors) · [Italiano](IT-Runtime-API-35-Trade-and-Vendors) · [Español](ES-Runtime-API-35-Trade-and-Vendors) · [繁體中文](ZH-TW-Runtime-API-35-Trade-and-Vendors) · [日本語](JA-Runtime-API-35-Trade-and-Vendors) · [한국어](KO-Runtime-API-35-Trade-and-Vendors)

# Laufzeit API – Handel und Anbieter

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-canceltrade"></a>
### [UO.CancelTrade](DE-UO-Topic-trade#uo-canceltrade)

[Handel](DE-UO-Topic-trade)

Bricht das Börsenfenster mit Index TradeNum aus der Liste der aktiven Börsen ab.

<a id="api-uo-clearshoplist"></a>
### [UO.ClearShopList](DE-UO-Topic-shops-vendors#uo-clearshoplist)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Löscht den gespeicherten Inhalt der Produktliste eines Anbieters.

<a id="api-uo-confirmtrade"></a>
### [UO.ConfirmTrade](DE-UO-Topic-trade#uo-confirmtrade)

[Handel](DE-UO-Topic-trade)

Bestätigt einen Austausch, indem das Bestätigungs-Kontrollkästchen für den Austausch mit dem Index TradeNum in der Liste der aktiven Austausche aktiviert wird.

<a id="api-uo-getshoplist"></a>
### [UO.GetShopList](DE-UO-Topic-shops-vendors#uo-getshoplist)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Gibt den Inhalt der neuesten Produktliste des Anbieters als Array von Zeichenfolgen zurück.

<a id="api-uo-gettradecontainer"></a>
### [UO.GetTradeContainer](DE-UO-Topic-trade#uo-gettradecontainer)

[Handel](DE-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gettradeopponent"></a>
### [UO.GetTradeOpponent](DE-UO-Topic-trade#uo-gettradeopponent)

[Handel](DE-UO-Topic-trade)

Gibt die Seriennummer (ID) des Gegners im angegebenen sicheren Austauschfenster zurück.

<a id="api-uo-gettradeopponentname"></a>
### [UO.GetTradeOpponentName](DE-UO-Topic-trade#uo-gettradeopponentname)

[Handel](DE-UO-Topic-trade)

Gibt den Namen des Gegners im angegebenen sicheren Austauschfenster zurück.

<a id="api-uo-istrade"></a>
### [UO.IsTrade](DE-UO-Topic-trade#uo-istrade)

[Handel](DE-UO-Topic-trade)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-sendshopreply"></a>
### [UO.SendShopReply](DE-UO-Topic-shops-vendors#uo-sendshopreply)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Übergibt die Antwortzeichenfolge an das zuletzt geöffnete Store-Fenster. Wenn kein Schaufenster vorhanden ist, wird ein Fehler gemeldet. Die Zeichenfolge muss mit dem Vertrag SendYokoShopReply des aktuellen Fensters übereinstimmen; Dies ist keine gewöhnliche NPC-Nachbildung.

<a id="api-uo-shop"></a>
### [UO.Shop](DE-UO-Topic-shops-vendors#uo-shop)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Öffnet das Menü des Kauf- und Verkaufslisteneditors.

<a id="api-uo-tradecheck"></a>
### [UO.TradeCheck](DE-UO-Topic-trade#uo-tradecheck)

[Handel](DE-UO-Topic-trade)

Gibt den „Prüf“-(Akzeptanz-)Status des Teilnehmers im sicheren Handelsfenster zurück.

<a id="api-uo-tradecontainer"></a>
### [UO.TradeContainer](DE-UO-Topic-trade#uo-tradecontainer)

[Handel](DE-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-tradecount"></a>
### [UO.TradeCount](DE-UO-Topic-trade#uo-tradecount)

[Handel](DE-UO-Topic-trade)

Gibt die Anzahl der aktiven sicheren Handelsfenster zurück.

<a id="api-uo-tradename"></a>
### [UO.TradeName](DE-UO-Topic-trade#uo-tradename)

[Handel](DE-UO-Topic-trade)

Gibt den Namen der anderen Partei aus dem aktiven Austauschfenster am Fensterindex von 0 zurück. Hierbei handelt es sich um Client-Fensterdaten, nicht um eine Suche nach einem Charakter in der Welt.

<a id="api-uo-tradeopponent"></a>
### [UO.TradeOpponent](DE-UO-Topic-trade#uo-tradeopponent)

[Handel](DE-UO-Topic-trade)

Gibt serial der anderen Seite des aktiven Austauschfensters als Hex-String zurück. Das Argument ist der Index des aktiven Fensters ab 0.

<a id="api-uo-vendormenu"></a>
### [UO.VendorMenu](DE-UO-Topic-shops-vendors#uo-vendormenu)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.
