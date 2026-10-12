[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# Laufzeit API – Elemente

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-addtype"></a>
### [UO.AddType](DE-UO-Topic-items#uo-addtype)

[Gegenstände](DE-UO-Topic-items)

Die Liste der Typen befindet sich auf der Registerkarte Objekttypen.

<a id="api-uo-count"></a>
### [UO.Count](DE-UO-Topic-search#uo-count)

[Suchen](DE-UO-Topic-search)

Sucht nach Gegenständen vom Typ ObjType im Rucksack des Charakters (nur oberste Ebene, keine Unterbehälter) und gibt die Gesamtzahl einschließlich Stapel ( FindFullQuantity ) zurück.

<a id="api-uo-countex"></a>
### [UO.CountEx](DE-UO-Topic-search#uo-countex)

[Suchen](DE-UO-Topic-search)

Sucht nach Elementen mit Typ ObjType und Farbe Color im angegebenen Container (nur oberste Ebene, keine Untercontainer) und gibt die Gesamtzahl einschließlich Stapel ( FindFullQuantity ) zurück.

<a id="api-uo-countground"></a>
### [UO.CountGround](DE-UO-Topic-search#uo-countground)

[Suchen](DE-UO-Topic-search)

Sucht nach Gegenständen vom Typ ObjType auf dem Boden und gibt die Gesamtzahl einschließlich Stapel ( FindFullQuantity ) zurück.

<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](DE-UO-Topic-items#uo-deleteobject)

[Gegenstände](DE-UO-Topic-items)

Entfernt den gespeicherten Objektnamen aus der Laufzeittabelle. Entfernt den Gegenstand nicht aus der Spielwelt. Wenn kein Name vorhanden ist, wird dies gemeldet.

<a id="api-uo-dragitem"></a>
### [UO.DragItem](DE-UO-Topic-items#uo-dragitem)

[Gegenstände](DE-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](DE-UO-Topic-conversion-compatibility#uo-euo2type)

[Konvertierung & Kompatibilität](DE-UO-Topic-conversion-compatibility)

Dekodiert den Buchstabeneintrag EasyUO in eine numerische Kennung. Beide Befehle verwenden DecodeEasyUoId; Das Ergebnis ist int, keine Hex-Zeichenfolge.

<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](DE-UO-Topic-search-Part-2#uo-getfounditems)

[Suchen](DE-UO-Topic-search)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getserial"></a>
### [UO.GetSerial](DE-UO-Topic-items#uo-getserial)

[Gegenstände](DE-UO-Topic-items)

Gibt den Objektparameter (standardmäßig den Spielercharakter) zurück – Serie.

<a id="api-uo-gettype"></a>
### [UO.GetType](DE-UO-Topic-items#uo-gettype)

[Gegenstände](DE-UO-Topic-items)

Gibt den Kunsttyp (art ID) des Objekts mit der angegebenen ObjID zurück.

<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](DE-UO-Topic-files-json-data#uo-getwordcount)

[Dateien / JSON / Daten](DE-UO-Topic-files-json-data)

Gibt die Anzahl der nicht leeren Teile einer Zeichenfolge zurück. Ohne Trennzeichen sind die Trennzeichen Leerzeichen. Als genaues Trennzeichen wird eine explizit angegebene nicht leere Zeichenfolge verwendet.

<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](DE-UO-Topic-items#uo-isobjectexists)

[Gegenstände](DE-UO-Topic-items)

Gibt true zurück, wenn das Objekt mit dem angegebenen ID im lokalen Objektcache vorhanden ist, andernfalls false .

<a id="api-uo-lastobject"></a>
### [UO.LastObject](DE-UO-Topic-items#uo-lastobject)

[Gegenstände](DE-UO-Topic-items)

Gibt die Seriennummer (ID) des letzten Objekts zurück, das über UseObject, UseType oder ähnliche Methoden verwendet wurde.

<a id="api-uo-linecount"></a>
### [UO.LineCount](DE-UO-Topic-journal#uo-linecount)

[Journal](DE-UO-Topic-journal)

Gibt die Anzahl der Übereinstimmungen zurück, die beim letzten Aufruf von InJournal oder InJournalBetweenTimes gefunden wurden.

<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](DE-UO-Topic-journal#uo-linemsgtype)

[Journal](DE-UO-Topic-journal)

Gibt den Nachrichtentyp des letzten gefundenen Protokolleintrags zurück.

<a id="api-uo-linetype"></a>
### [UO.LineType](DE-UO-Topic-journal#uo-linetype)

[Journal](DE-UO-Topic-journal)

Gibt den Typcode des letzten gefundenen Protokolleintrags zurück.

<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](DE-UO-Topic-items#uo-makefakeitem)

[Gegenstände](DE-UO-Topic-items)

Creates or updates a **local client-side ground `Item`** through the ClassicUO `World` item collection. The item is made drawable, receives the requested graphic/hue/count and world coordinates, and uses the current player's Z coordinate. When `serial=0`, C# allocates a free local item serial automatically.

<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](DE-UO-Topic-items-Part-2#uo-receiveobjectname)

[Gegenstände](DE-UO-Topic-items)

Sendet einen einzelnen Klick auf ein Objekt, um einen Namen anzufordern. Wenn eine Zeitüberschreitung angegeben ist, wird bis zu diesem Zeitraum auf das Erscheinen eines nicht leeren Namens gewartet, wobei mindestens 25 ms überprüft werden. Timeout in Millisekunden. Ohne das zweite Argument gibt es kein langes Warten. Der Befehl gibt nichts zurück; Lesen Sie den Namen mit GetName.

<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](DE-UO-Topic-search-Part-2#uo-setbadobject)

[Suchen](DE-UO-Topic-search)

Markiert Objekte des angegebenen Typs und der angegebenen Farbe innerhalb des angegebenen Radius für das Wegfindungssystem als unpassierbar.
