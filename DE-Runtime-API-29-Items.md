[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# Laufzeit API – Elemente

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-addtype"></a>
### [UO.AddType](DE-UO-Topic-items#uo-addtype)

[Gegenstände](DE-UO-Topic-items)

Speichert einen Anzeigenamen für den Element- oder Körpergrafiktyp mobile. Beispielsweise können Sie nach UO.AddType("bandage", 0x0E21) über den Namen „Bandage“ nach Bandagen suchen oder diese verwenden, ohne die Ziffer type in jeder Zeile zu wiederholen. Dabei wird ein Name → grafische Zuordnung eingerichtet, kein Element erstellt oder ein bestimmtes ID gespeichert.


<a id="api-uo-count"></a>
### [UO.Count](DE-UO-Topic-search#uo-count)

[Suchen](DE-UO-Topic-search)

Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen.


<a id="api-uo-countex"></a>
### [UO.CountEx](DE-UO-Topic-search#uo-countex)

[Suchen](DE-UO-Topic-search)

Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen.


<a id="api-uo-countground"></a>
### [UO.CountGround](DE-UO-Topic-search#uo-countground)

[Suchen](DE-UO-Topic-search)

Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen.


<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](DE-UO-Topic-items#uo-deleteobject)

[Gegenstände](DE-UO-Topic-items)

Entfernt den gespeicherten Objektnamen aus der Laufzeittabelle.


<a id="api-uo-dragitem"></a>
### [UO.DragItem](DE-UO-Topic-items#uo-dragitem)

[Gegenstände](DE-UO-Topic-items)

Nimmt einen bestimmten Gegenstand auf und merkt sich ihn für DropItem dieser Laufzeit.


<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](DE-UO-Topic-conversion-compatibility#uo-euo2type)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Dekodiert die EasyUO-Literalnotation in Basis 26 mit A=0.


<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](DE-UO-Topic-search-Part-2#uo-getfounditems)

[Suchen](DE-UO-Topic-search)

Erstellt eine Kopie der Liste ID der letzten normalen Suche.


<a id="api-uo-getserial"></a>
### [UO.GetSerial](DE-UO-Topic-items#uo-getserial)

[Gegenstände](DE-UO-Topic-items)

Löst den Objektnamen in seinen serial auf und formatiert serial als Hex-String.


<a id="api-uo-gettype"></a>
### [UO.GetType](DE-UO-Topic-items#uo-gettype)

[Gegenstände](DE-UO-Topic-items)

Liest den numerischen graphic eines Elements oder body eines Zeichens.


<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](DE-UO-Topic-files-json-data#uo-getwordcount)

[Dateien / JSON / Daten](DE-UO-Topic-files-json-data)

Zählt nicht leere Textfelder. Ermöglicht Ihnen, die Anzahl der Koordinaten vor dem Parsen zu überprüfen und die Grenzen der Aufzählung der Liste zu bestimmen.


<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](DE-UO-Topic-items#uo-isobjectexists)

[Gegenstände](DE-UO-Topic-items)

Überprüft das Vorhandensein eines nicht gelöschten Objekts in der lokalen Welt des Clients.


<a id="api-uo-lastobject"></a>
### [UO.LastObject](DE-UO-Topic-items#uo-lastobject)

[Gegenstände](DE-UO-Topic-items)

Liest serial des zuletzt verwendeten Objekts.


<a id="api-uo-linecount"></a>
### [UO.LineCount](DE-UO-Topic-journal#uo-linecount)

[Journal](DE-UO-Topic-journal)

Liest die Anzahl der übereinstimmenden Zeilen aus der letzten Suche.


<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](DE-UO-Topic-journal#uo-linemsgtype)

[Journal](DE-UO-Topic-journal)

Gibt den Netzwerknachrichtentyp des ausgewählten Protokolleintrags zurück.


<a id="api-uo-linetype"></a>
### [UO.LineType](DE-UO-Topic-journal#uo-linetype)

[Journal](DE-UO-Topic-journal)

Gibt die Textkategorie des ausgewählten Protokolleintrags zurück.


<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](DE-UO-Topic-items#uo-makefakeitem)

[Gegenstände](DE-UO-Topic-items)

Erstellt oder ändert nur ein lokales Clientelement.


<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](DE-UO-Topic-items-Part-2#uo-receiveobjectname)

[Gegenstände](DE-UO-Topic-items)

Fordert den Namen eines Objekts mit einer Einzelklick-Anfrage an.


<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](DE-UO-Topic-search-Part-2#uo-setbadobject)

[Suchen](DE-UO-Topic-search)

Schließt die folgenden Routen aus und fragt die Pfade von Zellen um geladene Weltobjekte ab, die von graphic und hue ausgewählt wurden.
