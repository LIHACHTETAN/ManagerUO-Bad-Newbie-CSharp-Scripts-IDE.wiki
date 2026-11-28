[Українська](Runtime-API-35-Trade-and-Vendors) · [Русский](RU-Runtime-API-35-Trade-and-Vendors) · [English](EN-Runtime-API-35-Trade-and-Vendors) · [Deutsch](DE-Runtime-API-35-Trade-and-Vendors) · [Français](FR-Runtime-API-35-Trade-and-Vendors) · [Italiano](IT-Runtime-API-35-Trade-and-Vendors) · [Español](ES-Runtime-API-35-Trade-and-Vendors) · [繁體中文](ZH-TW-Runtime-API-35-Trade-and-Vendors) · [日本語](JA-Runtime-API-35-Trade-and-Vendors) · [한국어](KO-Runtime-API-35-Trade-and-Vendors)

# Laufzeit API – Handel und Anbieter

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-canceltrade"></a>
### [UO.CancelTrade](DE-UO-Topic-trade#uo-canceltrade)

[Handel](DE-UO-Topic-trade)

Bricht den ausgewählten Austausch ab und schließt sein Fenster.


<a id="api-uo-clearshoplist"></a>
### [UO.ClearShopList](DE-UO-Topic-shops-vendors#uo-clearshoplist)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Entfernt die Regeln für den automatischen Kauf und Verkauf des aktiven Profils.


<a id="api-uo-confirmtrade"></a>
### [UO.ConfirmTrade](DE-UO-Topic-trade#uo-confirmtrade)

[Handel](DE-UO-Topic-trade)

Setzt das benutzerdefinierte Zustimmungsflag für die ausgewählte Börse.


<a id="api-uo-getshoplist"></a>
### [UO.GetShopList](DE-UO-Topic-shops-vendors#uo-getshoplist)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Liest die Produkte des letzten aktiven Angebots des NPC-Verkäufers. Ermöglicht die Überprüfung von Art, Menge und Preis vor dem Kauf oder Verkauf.


<a id="api-uo-gettradecontainer"></a>
### [UO.GetTradeContainer](DE-UO-Topic-trade#uo-gettradecontainer)

[Handel](DE-UO-Topic-trade)

Gibt den numerischen serial eines von zwei Austauschcontainern zurück.


<a id="api-uo-gettradeopponent"></a>
### [UO.GetTradeOpponent](DE-UO-Topic-trade#uo-gettradeopponent)

[Handel](DE-UO-Topic-trade)

Gibt den numerischen serial des Partnerzeichens zurück.


<a id="api-uo-gettradeopponentname"></a>
### [UO.GetTradeOpponentName](DE-UO-Topic-trade#uo-gettradeopponentname)

[Handel](DE-UO-Topic-trade)

Gibt den zusammen mit dem Austauschfenster erhaltenen Partnernamen zurück.


<a id="api-uo-istrade"></a>
### [UO.IsTrade](DE-UO-Topic-trade#uo-istrade)

[Handel](DE-UO-Topic-trade)

Prüft, ob ein sicheres Austauschfenster geöffnet ist.


<a id="api-uo-sendshopreply"></a>
### [UO.SendShopReply](DE-UO-Topic-shops-vendors#uo-sendshopreply)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Sendet die Produktauswahl an das letzte aktive Angebot des NPC-Verkäufers. Die Richtung der Transaktion wird durch das Angebot bestimmt: Kauf von NPC oder Verkauf an ihn.


<a id="api-uo-shop"></a>
### [UO.Shop](DE-UO-Topic-shops-vendors#uo-shop)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Druckt eine lokale Liste der Handelslinien.


<a id="api-uo-tradecheck"></a>
### [UO.TradeCheck](DE-UO-Topic-trade#uo-tradecheck)

[Handel](DE-UO-Topic-trade)

Liest Zustimmungsflags; Das Drei-Parameter-Formular ändert auch sein eigenes Kontrollkästchen.


<a id="api-uo-tradecontainer"></a>
### [UO.TradeContainer](DE-UO-Topic-trade#uo-tradecontainer)

[Handel](DE-UO-Topic-trade)

Gibt serial seines Austauschcontainers als Hex-String zurück.


<a id="api-uo-tradecount"></a>
### [UO.TradeCount](DE-UO-Topic-trade#uo-tradecount)

[Handel](DE-UO-Topic-trade)

Gibt die Anzahl der offenen Austauschfenster zurück.


<a id="api-uo-tradename"></a>
### [UO.TradeName](DE-UO-Topic-trade#uo-tradename)

[Handel](DE-UO-Topic-trade)

Gibt den Namen des Partners aus dem Austauschfenster nach Index von Null zurück.


<a id="api-uo-tradeopponent"></a>
### [UO.TradeOpponent](DE-UO-Topic-trade#uo-tradeopponent)

[Handel](DE-UO-Topic-trade)

Gibt serial des Partnercontainers als Hex-String zurück; Dies ist kein ID-Zeichen.


<a id="api-uo-vendormenu"></a>
### [UO.VendorMenu](DE-UO-Topic-shops-vendors#uo-vendormenu)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Verwendet einen Verkäufer oder registriert einen permanenten Menü-Hook.
