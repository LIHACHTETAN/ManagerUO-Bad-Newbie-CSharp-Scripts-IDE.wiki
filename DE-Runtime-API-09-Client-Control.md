[Українська](Runtime-API-09-Client-Control) · [Русский](RU-Runtime-API-09-Client-Control) · [English](EN-Runtime-API-09-Client-Control) · [Deutsch](DE-Runtime-API-09-Client-Control) · [Français](FR-Runtime-API-09-Client-Control) · [Italiano](IT-Runtime-API-09-Client-Control) · [Español](ES-Runtime-API-09-Client-Control) · [繁體中文](ZH-TW-Runtime-API-09-Client-Control) · [日本語](JA-Runtime-API-09-Client-Control) · [한국어](KO-Runtime-API-09-Client-Control)

# Laufzeit API – Client-Verwaltung

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-click"></a>
### [UO.Click](DE-UO-Topic-mouse-keyboard#uo-click)

[Maus und Tastatur](DE-UO-Topic-mouse-keyboard)

Führt einen einzelnen Klick (nicht zu verwechseln mit der Verwendung eines Fadenkreuzes) auf ein Objekt aus, wodurch normalerweise der Name des Objekts angezeigt wird.

<a id="api-uo-clickonobject"></a>
### [UO.ClickOnObject](DE-UO-Topic-items#uo-clickonobject)

[Gegenstände](DE-UO-Topic-items)

Sendet einen einzelnen Klick auf ein Objekt mit der angegebenen ObjID.

<a id="api-uo-clienthide"></a>
### [UO.ClientHide](DE-UO-Topic-client-ui#uo-clienthide)

[Client UI](DE-UO-Topic-client-ui)

Bewirkt, dass der angegebene serial lokal über die Client-Bridge ausgeblendet wird. Gibt nach dem Aufruf 1 zurück, sodass dieses Ergebnis nicht beweist, dass das Objekt existierte oder ausgeblendet war. Für die interaktive Auswahl verwenden Sie Hide().

<a id="api-uo-hide"></a>
### [UO.Hide](DE-UO-Topic-client-ui#uo-hide)

[Client UI](DE-UO-Topic-client-ui)

Ermöglicht einem Fadenkreuz ohne Argument, ein Element oder Zeichen lokal auszublenden. Hide(serial) verbirgt das angegebene geladene Objekt auf der Clientseite. Du kannst dich nicht verstecken. Das Serverobjekt wird nicht gelöscht, die Fähigkeit „Ausblenden“ wird nicht angewendet; Server-Updates machen das Objekt möglicherweise wieder sichtbar.

<a id="api-uo-lclick"></a>
### [UO.LClick](DE-UO-Topic-mouse-keyboard#uo-lclick)

[Maus und Tastatur](DE-UO-Topic-mouse-keyboard)

Bewegt den Zeiger nach x,y und emuliert je nach Befehlsname einen Links-/Rechts-Einzel-/Doppelklick. Die Koordinaten beziehen sich auf das Client-Fenster, nicht auf die Zellen der Spielwelt.

<a id="api-uo-ldblclick"></a>
### [UO.LDblClick](DE-UO-Topic-mouse-keyboard#uo-ldblclick)

[Maus und Tastatur](DE-UO-Topic-mouse-keyboard)

Bewegt den Zeiger nach x,y und emuliert je nach Befehlsname einen Links-/Rechts-Einzel-/Doppelklick. Die Koordinaten beziehen sich auf das Client-Fenster, nicht auf die Zellen der Spielwelt.

<a id="api-uo-rclick"></a>
### [UO.RClick](DE-UO-Topic-mouse-keyboard#uo-rclick)

[Maus und Tastatur](DE-UO-Topic-mouse-keyboard)

Bewegt den Zeiger nach x,y und emuliert je nach Befehlsname einen Links-/Rechts-Einzel-/Doppelklick. Die Koordinaten beziehen sich auf das Client-Fenster, nicht auf die Zellen der Spielwelt.

<a id="api-uo-rdblclick"></a>
### [UO.RDblClick](DE-UO-Topic-mouse-keyboard#uo-rdblclick)

[Maus und Tastatur](DE-UO-Topic-mouse-keyboard)

Bewegt den Zeiger nach x,y und emuliert je nach Befehlsname einen Links-/Rechts-Einzel-/Doppelklick. Die Koordinaten beziehen sich auf das Client-Fenster, nicht auf die Zellen der Spielwelt.
