[Українська](Runtime-API-35-Trade-and-Vendors) · [Русский](RU-Runtime-API-35-Trade-and-Vendors) · [English](EN-Runtime-API-35-Trade-and-Vendors) · [Deutsch](DE-Runtime-API-35-Trade-and-Vendors) · [Français](FR-Runtime-API-35-Trade-and-Vendors) · [Italiano](IT-Runtime-API-35-Trade-and-Vendors) · [Español](ES-Runtime-API-35-Trade-and-Vendors) · [繁體中文](ZH-TW-Runtime-API-35-Trade-and-Vendors) · [日本語](JA-Runtime-API-35-Trade-and-Vendors) · [한국어](KO-Runtime-API-35-Trade-and-Vendors)

# Runtime API - Commercio e venditori

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-canceltrade"></a>
### [UO.CancelTrade](IT-UO-Topic-trade#uo-canceltrade)

[Commercio](IT-UO-Topic-trade)

Cancella la finestra degli scambi con indice TradeNum dall'elenco degli scambi attivi.

<a id="api-uo-clearshoplist"></a>
### [UO.ClearShopList](IT-UO-Topic-shops-vendors#uo-clearshoplist)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Cancella i contenuti salvati dell'elenco dei prodotti di un fornitore.

<a id="api-uo-confirmtrade"></a>
### [UO.ConfirmTrade](IT-UO-Topic-trade#uo-confirmtrade)

[Commercio](IT-UO-Topic-trade)

Conferma uno scambio selezionando la casella di conferma per lo scambio con indice TradeNum nell'elenco degli scambi attivi.

<a id="api-uo-getshoplist"></a>
### [UO.GetShopList](IT-UO-Topic-shops-vendors#uo-getshoplist)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Restituisce il contenuto dell'ultimo elenco di prodotti del fornitore come un array di stringhe.

<a id="api-uo-gettradecontainer"></a>
### [UO.GetTradeContainer](IT-UO-Topic-trade#uo-gettradecontainer)

[Commercio](IT-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gettradeopponent"></a>
### [UO.GetTradeOpponent](IT-UO-Topic-trade#uo-gettradeopponent)

[Commercio](IT-UO-Topic-trade)

Restituisce il numero di serie (ID) dell'avversario nella finestra di scambio sicuro specificata.

<a id="api-uo-gettradeopponentname"></a>
### [UO.GetTradeOpponentName](IT-UO-Topic-trade#uo-gettradeopponentname)

[Commercio](IT-UO-Topic-trade)

Restituisce il nome dell'avversario nella finestra di scambio sicuro specificata.

<a id="api-uo-istrade"></a>
### [UO.IsTrade](IT-UO-Topic-trade#uo-istrade)

[Commercio](IT-UO-Topic-trade)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-sendshopreply"></a>
### [UO.SendShopReply](IT-UO-Topic-shops-vendors#uo-sendshopreply)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Passa la stringa di risposta all'ultima finestra del negozio aperta. Se non è presente alcuna finestra del negozio, segnala un errore. La stringa deve corrispondere al contratto SendYokoShopReply della finestra corrente; Questa non è una normale replica NPC.

<a id="api-uo-shop"></a>
### [UO.Shop](IT-UO-Topic-shops-vendors#uo-shop)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Apre il menu dell'editor degli elenchi di acquisto e vendita.

<a id="api-uo-tradecheck"></a>
### [UO.TradeCheck](IT-UO-Topic-trade#uo-tradecheck)

[Commercio](IT-UO-Topic-trade)

Restituisce lo stato di "controllo" (accettazione) del partecipante nella finestra di trading sicuro.

<a id="api-uo-tradecontainer"></a>
### [UO.TradeContainer](IT-UO-Topic-trade#uo-tradecontainer)

[Commercio](IT-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-tradecount"></a>
### [UO.TradeCount](IT-UO-Topic-trade#uo-tradecount)

[Commercio](IT-UO-Topic-trade)

Restituisce il numero di finestre di trading sicure attive.

<a id="api-uo-tradename"></a>
### [UO.TradeName](IT-UO-Topic-trade#uo-tradename)

[Commercio](IT-UO-Topic-trade)

Restituisce il nome dell'altra parte dalla finestra di scambio attiva all'indice della finestra da 0. Questi sono i dati della finestra del client, non la ricerca di un personaggio nel mondo.

<a id="api-uo-tradeopponent"></a>
### [UO.TradeOpponent](IT-UO-Topic-trade#uo-tradeopponent)

[Commercio](IT-UO-Topic-trade)

Restituisce serial dell'altro lato della finestra di scambio attiva come stringa esadecimale. L'argomento è l'indice della finestra attiva da 0.

<a id="api-uo-vendormenu"></a>
### [UO.VendorMenu](IT-UO-Topic-shops-vendors#uo-vendormenu)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.
