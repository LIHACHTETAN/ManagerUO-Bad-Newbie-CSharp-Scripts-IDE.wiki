[Українська](Runtime-API-30-Targeting) · [Русский](RU-Runtime-API-30-Targeting) · [English](EN-Runtime-API-30-Targeting) · [Deutsch](DE-Runtime-API-30-Targeting) · [Français](FR-Runtime-API-30-Targeting) · [Italiano](IT-Runtime-API-30-Targeting) · [Español](ES-Runtime-API-30-Targeting) · [繁體中文](ZH-TW-Runtime-API-30-Targeting) · [日本語](JA-Runtime-API-30-Targeting) · [한국어](KO-Runtime-API-30-Targeting)

# Laufzeit API – Visier und Ziele

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-canceltarget"></a>
### [UO.CancelTarget](DE-UO-Topic-targeting#uo-canceltarget)

[Targeting](DE-UO-Topic-targeting)

Überschreibt den aktuellen Zielcursor, wenn dieser aktiv ist.

<a id="api-uo-cancelwaittarget"></a>
### [UO.CancelWaitTarget](DE-UO-Topic-targeting#uo-cancelwaittarget)

[Targeting](DE-UO-Topic-targeting)

Bricht die aktuelle Zielfalle ab (eingestellt über WaitTargetObject, WaitTargetXYZ, WaitTargetTile usw.)

<a id="api-uo-clientrequestobjecttarget"></a>
### [UO.ClientRequestObjectTarget](DE-UO-Topic-targeting#uo-clientrequestobjecttarget)

[Targeting](DE-UO-Topic-targeting)

Öffnet das Fadenkreuz für die lokale Element-/Zeichenauswahl des Benutzers. Setzt die vorherige Antwort zurück. Dies ist keine Server-Fadenkreuzerwartung oder ein automatisches Ziel. Lesen Sie das Ergebnis bis ClientTargetResponse nach ClientTargetResponsePresent/WaitForClientTargetResponse ab. Die Wahl des Landes wird nicht als Objekt betrachtet; Der veraltete Rückruf der vorherigen Anfrage wird ignoriert.

<a id="api-uo-clientrequesttiletarget"></a>
### [UO.ClientRequestTileTarget](DE-UO-Topic-targeting#uo-clientrequesttiletarget)

[Targeting](DE-UO-Topic-targeting)

Öffnet die lokale Ansicht des Benutzers, die die Auswahl von Kacheln und Objekten ermöglicht. Die Antwort erfolgt über ClientTargetResponse; Die neue Anfrage setzt die alte Antwort zurück.

<a id="api-uo-clienttargetresponse"></a>
### [UO.ClientTargetResponse](DE-UO-Topic-targeting#uo-clienttargetresponse)

[Targeting](DE-UO-Topic-targeting)

Gibt eine Kopie des Arrays [serial, graphic, x, y, z] zurück. Für Erde/statisch ist serial gleich 0. Bei einem Abbruch oder einer ungeeigneten Auswahl vor der Antwort ist das Array leer. Überprüfen Sie zunächst die Länge. Die Tatsache, dass eine Auswahl abgeschlossen wurde, garantiert keine fünf Elemente.

<a id="api-uo-clienttargetresponsepresent"></a>
### [UO.ClientTargetResponsePresent](DE-UO-Topic-targeting#uo-clienttargetresponsepresent)

[Targeting](DE-UO-Topic-targeting)

Gibt 1 zurück, wenn der Rückruf der letzten Benutzerauswahl bereits abgeschlossen ist, andernfalls 0. Die Fertigstellung kann eine Stornierung bedeuten; Überprüfen Sie die Länge von ClientTargetResponse() separat.

<a id="api-uo-iswaittargetactive"></a>
### [UO.IsWaitTargetActive](DE-UO-Topic-targeting#uo-iswaittargetactive)

[Targeting](DE-UO-Topic-targeting)

Gibt true zurück, wenn die Falle des Ziels derzeit scharfgeschaltet ist, d. h. ein vorheriger Anruf WaitTargetObject, WaitTargetSelf, WaitTargetLast, WaitTargetTile, WaitTargetXYZ, WaitTargetType oder WaitTargetGround hat eine Antwort an das Ziel in die Warteschlange gestellt, was noch nicht funktioniert hat.

<a id="api-uo-target"></a>
### [UO.Target](DE-UO-Topic-targeting#uo-target)

[Targeting](DE-UO-Topic-targeting)

Unterschiedliche Überladungen führen unterschiedliche Vorgänge aus. Target() bricht das aktuelle/vorbereitete Ziel ab. Target(object) stellt das Objekt wie WaitTargetObject in die Warteschlange. Target(targetKey,target) sendet eine Protokollantwort mit einer expliziten Ziel-ID; Das Ziel kann serial, ein benanntes Objekt oder die Zeichenfolge „lasttile“ sein. Die sieben Argumente spezifizieren targetKey, Objekt, targetType, graphic/type, x,y,z; targetType=0 – Objekt, 1 – Zelle. Für ein normales Skript werden WaitTargetObject/WaitTargetTile bevorzugt: targetKey für ein Low-Level-Formular muss mit der Serveranforderung übereinstimmen.

<a id="api-uo-targetbyresource"></a>
### [UO.TargetByResource](DE-UO-Topic-targeting#uo-targetbyresource)

[Targeting](DE-UO-Topic-targeting)

Sendet ein „Target by Resource“-Paket an den Server, das auf das angegebene Objekt mit dem Ressourcentyp abzielt.

<a id="api-uo-targetid"></a>
### [UO.TargetID](DE-UO-Topic-targeting#uo-targetid)

[Targeting](DE-UO-Topic-targeting)

Gibt ID des aktuellen Zielcursors zurück.

<a id="api-uo-targeting"></a>
### [UO.Targeting](DE-UO-Topic-targeting#uo-targeting)

[Targeting](DE-UO-Topic-targeting)

Gibt 1 zurück, wenn die Server-/Client-Targeting-Engine TargetManager derzeit aktiv ist, andernfalls 0. Bei der Prüfung wird weder ein Ziel ausgewählt noch eine Antwort in die Warteschlange gestellt.

<a id="api-uo-targetpresent"></a>
### [UO.TargetPresent](DE-UO-Topic-targeting#uo-targetpresent)

[Targeting](DE-UO-Topic-targeting)

Gibt 1 zurück, wenn die Server-/Client-Targeting-Engine TargetManager derzeit aktiv ist, andernfalls 0. Bei der Prüfung wird weder ein Ziel ausgewählt noch eine Antwort in die Warteschlange gestellt.

<a id="api-uo-targettoobject"></a>
### [UO.TargetToObject](DE-UO-Topic-targeting#uo-targettoobject)

[Targeting](DE-UO-Topic-targeting)

Ruft in diesem Build WaitTargetObject auf und fügt serial in die Antwortwarteschlange ein. Daher kann das Team eine Antwort vorbereiten, noch bevor der Server-Sicht erscheint. Es gibt keinen Rückgabewert; Das Senden einer Antwort garantiert nicht den Erfolg der Serveraktion.

<a id="api-uo-targettotile"></a>
### [UO.TargetToTile](DE-UO-Topic-targeting#uo-targettotile)

[Targeting](DE-UO-Topic-targeting)

Stellt die Antwort type,x,y,z über WaitTargetTile in die Warteschlange des Serverziels. Der Name TargetToTile bedeutet nicht unbedingt eine sofortige Reaktion: Wenn noch keine Sicht vorhanden ist, bleibt die Reaktion vorbereitet.

<a id="api-uo-targettoxyz"></a>
### [UO.TargetToXYZ](DE-UO-Topic-targeting#uo-targettoxyz)

[Targeting](DE-UO-Topic-targeting)

Platziert X-, Y- und Z-Koordinaten in der Antwortwarteschlange des Serverziels mit graphic/type=0. Es werden Spielkartenkoordinaten verwendet, keine Bildschirmpixel.

<a id="api-uo-tickstarget"></a>
### [UO.TicksTarget](DE-UO-Topic-targeting#uo-tickstarget)

[Targeting](DE-UO-Topic-targeting)

Gibt den gespeicherten Wert von UO.Timer zum Zeitpunkt der Vorbereitung des Ziels in den entsprechenden Befehlen zurück. Die Einheit ist eine Zehntelsekunde; ist kein ID Anblick.

<a id="api-uo-waitforclienttargetresponse"></a>
### [UO.WaitForClientTargetResponse](DE-UO-Topic-targeting#uo-waitforclienttargetresponse)

[Targeting](DE-UO-Topic-targeting)

Wartet darauf, dass der Benutzer die letzte lokale Auswahl abschließt: 1 – Rückruf empfangen, 0 – Timeout. Parameter in Millisekunden, Polling-Schritt nicht länger als 25 ms. Durch das Abbrechen wird auch die Anfrage beendet. Überprüfen Sie daher das Array ClientTargetResponse().

<a id="api-uo-waitfortarget"></a>
### [UO.WaitForTarget](DE-UO-Topic-targeting#uo-waitfortarget)

[Targeting](DE-UO-Topic-targeting)

Wartet nicht länger als die angegebene Anzahl von Millisekunden, bis das Fadenkreuz des Servers angezeigt wird. Gibt 1 zurück, wenn der Bereich vorhanden ist, und 0, wenn die Zeit abgelaufen ist. Null oder ein negativer Timeout bedeutet, dass die Prüfung ohne lange Wartezeit erfolgt. Der Abfragezeitraum beträgt in diesem Build nicht mehr als 25 ms; die Aussage der alten Referenz zu 100 ms trifft hier nicht zu. Wählt kein Objekt aus und legt kein automatisches Ziel fest. Das allgemeine TargetManager wird überprüft: Auch der aktive lokale Auswahlcursor kann das Ergebnis beeinflussen. Verwenden Sie ClientRequestObjectTarget nicht als Möglichkeit, auf eine Serveranfrage zu warten.

<a id="api-uo-waittarget"></a>
### [UO.WaitTarget](DE-UO-Topic-targeting#uo-waittarget)

[Targeting](DE-UO-Topic-targeting)

Kompakte automatische Zielauswahl. Das spezifische serial/benannte Objekt wird direkt in die Warteschlange gestellt. Die Werte 0 und -1 ermöglichen die Suche nach geladenen Zeichen/Elementen mit den Filtern type, Farbe, Entfernung, Bekanntheit, Nähe und maxZ; Ignore wird berücksichtigt. Wenn keine Übereinstimmung vorliegt, wird das vorbereitete Ziel gelöscht. Das Team beginnt nicht mit dem Wirken oder Verwenden des Gegenstands.

<a id="api-uo-waittargetground"></a>
### [UO.WaitTargetGround](DE-UO-Topic-targeting#uo-waittargetground)

[Targeting](DE-UO-Topic-targeting)

Sucht anhand von Grafiken und optionaler Farbe nach einem geladenen Gegenstand auf dem Boden und platziert ihn dann serial in der Zielwarteschlange. Dies ist eine Suche nach einem Element, nicht nach einer statischen Kartenkachel. Wenn kein Ergebnis vorliegt, wird die nächste automatische Antwort abgebrochen.

<a id="api-uo-waittargetlast"></a>
### [UO.WaitTargetLast](DE-UO-Topic-targeting#uo-waittargetlast)

[Targeting](DE-UO-Topic-targeting)

Platziert lasttarget in der Antwortwarteschlange für das Serverziel. Stellen Sie sicher, dass das letzte Ziel noch gültig ist.

<a id="api-uo-waittargetobject"></a>
### [UO.WaitTargetObject](DE-UO-Topic-targeting#uo-waittargetobject)

[Targeting](DE-UO-Topic-targeting)

Platziert serial in der Antwortwarteschlange für das Serverziel. Ist die Sicht bereits vorhanden, kann der Manager sofort reagieren; andernfalls wartet das Ziel auf den nächsten Anblick. Zwei Argumente geben eine Folge von zwei Objekten an. Dieser Befehl löst nicht die Aktion selbst aus (Wirkung, Verwendung eines Werkzeugs oder einer Fertigkeit). Die Zeichenfolgenform löst benannte Objekte auf, z. B. self und lasttarget.

<a id="api-uo-waittargetobjecttype"></a>
### [UO.WaitTargetObjectType](DE-UO-Topic-targeting#uo-waittargetobjecttype)

[Targeting](DE-UO-Topic-targeting)

Bereitet eine Sequenz aus zwei Zielen vor: einer explizit angegebenen Objekt-ID und einem auf dem Boden gefundenen grafischen Objekt type/Farbe. Wird eines der Objekte nicht gefunden, wird das nächste automatische Ziel abgebrochen.

<a id="api-uo-waittargetself"></a>
### [UO.WaitTargetSelf](DE-UO-Topic-targeting#uo-waittargetself)

[Targeting](DE-UO-Topic-targeting)

Platziert das aktuelle Zeichen in der Antwortwarteschlange für das Server-Fadenkreuz. Entspricht WaitTargetObject(„self“).

<a id="api-uo-waittargettile"></a>
### [UO.WaitTargetTile](DE-UO-Topic-targeting#uo-waittargettile)

[Targeting](DE-UO-Topic-targeting)

Platziert Kachelkoordinaten in der Antwortwarteschlange für das Serverziel. Das Ein-Argument-Formular akzeptiert nur die Zeichenfolge „lasttile“. Fehlt die letzte Kachel, wird die nächste automatische Antwort abgebrochen. Die x,y,z-Form verwendet graphic/type=0; Mit der Form type,x,y,z können Sie Grafiken angeben. Verwenden Sie gültige Kartenkoordinaten und Höhenangaben. Dies ist kein Mausbefehl zur Geländeauswahl.

<a id="api-uo-waittargettype"></a>
### [UO.WaitTargetType](DE-UO-Topic-targeting#uo-waittargettype)

[Targeting](DE-UO-Topic-targeting)

Sucht nach einem Element der angegebenen Grafik im Rucksack, einschließlich des geladenen Inhalts von Untercontainern, und platziert das gefundene serial in der Zielwarteschlange. Die ausgelassene Farbe ist -1 (beliebige Farbe). Sollte ein Artikel fehlen, meldet es dies und bricht die nächste automatische Antwort ab.
