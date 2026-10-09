# UO.NewMoveXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Bewegt den Charakter zu X/Y, wartet auf das Ende und prüft die Zielerreichung; unterstützt zusätzliche Einschränkungen und callback.

## Genaue Syntax

```text
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any, openDoors:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any, openDoors:Any, stopOnStuck:Any) -> Integer
```

## Parameter

- `Xdst` — Zielweltkoordinate X, 0..65535. Dies ist nicht serial und keine Position innerhalb eines Gumps.
- `x` — Zielweltkoordinate X, 0..65535. Dies ist nicht serial und keine Position innerhalb eines Gumps.
- `Ydst` — Zielweltkoordinate Y, 0..65535.
- `y` — Zielweltkoordinate Y, 0..65535.
- `Optimized` — TRUE – normaler Modus zum Suchen und Überprüfen des Pfads vorwärts; FALSE – reduzierte Heuristik und Prüfung des nächsten Schritts. FALSE deaktiviert die Hindernisvermeidung nicht.
- `Accuracy` — Toleranz für X und Y in Zellen: Beide Abweichungen müssen hineinpassen. Der Wert ist auf den Bereich 0..20 begrenzt; 0 erfordert genau X/Y.
- `Running` — TRUE/1 – Anforderung ausführen, FALSE/0 – Schritt. Es bestehen weiterhin Verzögerungen bei der Serverbewegung. Es ist kein Geschwindigkeitsmultiplikator.
- `StepCallback` — Optionaler SUB/Funktionsname als String. Empfängt die tatsächlichen x, y, z als drei Integer nach einer festgestellten Positionsänderung; Sie können mit ihnen sofort rechnen. 0 oder eine leere Zeichenfolge unterbrechen den Anruf. Unit oder ein numerisches Ergebnis ungleich Null bewegt sich weiter; 0 stoppt. Eine andere Zahl ungleich Null anstelle eines Namens ist ein Fehler.
- `timeout` — Optionales Timeout-Limit in Millisekunden; Ein fehlendes Argument 0 und ein negativer Wert weisen auf das Fehlen dieser zusätzlichen Grenze hin.
- `maxSteps` — Eine optionale Begrenzung der beobachteten Positionsänderungen, nicht der Netzwerkpakete. 0/negativ/abwesend – ohne diese Begrenzung. Zwischen den Umfragen können mehrere Schritte liegen, daher handelt es sich hierbei nicht um einen genauen Zellenzähler.
- `maxDistance` — Eine optionale Begrenzung der anfänglichen Entfernung max(abs(dx),abs(dy)) zum Ziel. 0/absence deaktiviert es. Dies ist nicht die erlaubte Abweichung während der Durchquerung und nicht die Länge des gefundenen Pfades.
- `AccuracyZ` — Höhentoleranz: abs (tatsächliches Z – erforderliches Z), begrenzt durch 0..255. Null erfordert eine genaue Höhe; 255 deaktiviert im Wesentlichen die Z-Beschränkung. Für NewMoveXY entspricht das Ziel Z dem Z des Charakters bei der Beschwörung; Die Standardtoleranz ist 255.
- `avoidMobiles` — Optionales Flag: TRUE verbietet die Weitergabe gezählter Zeichen; FALSE erlaubt den Versuch. Ohne Argument wird moveThroughNPC verwendet. Der Server verweigert möglicherweise weiterhin den Zugriff.
- `openDoors` — Optionale Flagge zum Öffnen von Türen unterwegs. Ohne Argument wird moveOpenDoor verwendet; TRUE bietet keinen Zugang zu verschlossenen Türen.
- `stopOnStuck` — TRUE beendet die Bewegung mit 0, wenn sich nach der Planung ca. 1000 ms X/Y/Z nicht geändert haben. Aktive Such- und Neuberechnungsabschnitte setzen diesen Timer zurück; Der separate timeout ist weiterhin in Betrieb. Standard FALSE.

## Rückgabewert

Integer 1 – am Ende der Prüfung befindet sich der Charakter in der vorgegebenen Toleranz X/Y/Z, auch wenn er bereits vor der Herausforderung dort war. Integer 0 – ungültige Koordinaten, Startfehler, nicht erreichter Punkt oder ausgelöste Stoppbedingung. Dies ist nicht die Anzahl der Schritte oder serial; Im Falle einer Notfallstornierung wird der Vorgang abgebrochen, anstatt 0 normal zurückzugeben.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Die vollständige Route A* wird vor dem ersten Schritt in kurzen Abschnitten zwischen Client-Updates erstellt. Wenn Optimized=TRUE, werden die folgenden 4-Zellen des Pfads überprüft; bei FALSE - der nächste Schritt. Hierbei handelt es sich um eine Überprüfung des bereits berechneten Pfades und nicht der Entfernung der gesamten Route und nicht der Umleitungsregler beim Bewegen der Maus.
- Ein DenyWalk-Serverausfall oder ein neues Hindernis erfordert eine Neuberechnung von der aktuellen Position nach Abschluss der Schrittwarteschlange. Die Anzahl der Wiederholungen und die Häufigkeit der Neuberechnung sind begrenzt; Wegmangel kann die Bewegung mit 0 beenden.
- Die Route gehört zu der Prozedur, die sie gestartet hat: Ihr Notstopp bricht den verbleibenden automatischen Pfad ab. Wenn die Route bereits durch einen anderen Lauf oder Benutzer ersetzt wurde, hat die Stornierung des vorherigen Eigentümers keine Auswirkungen auf die neue Route. Bereits gesendete Schritte werden nicht zurückgerufen.
- SetBadLocation und SetBadObject werden als Momentaufnahme der aktuellen runtime-Verbote angewendet, wenn die Route gestartet wird. Sie werden bei der internen Neuberechnung gespeichert. Das Ändern oder Löschen von Listen wirkt sich auf die nächste Route aus, anstatt eine bereits laufende Route zu überschreiben.
- Nach Annahme der Anfrage wartet der Aufruf auf den Skript-Thread. Die anfängliche Suche und Neuberechnung werden für den Spielstream in Portionen durchgeführt: maximal eine 32-Knotenerweiterung und ein weiches Budget von etwa 1 ms pro Portion. Eine aufwändige Zellenkontrolle oder Kartenlesung kann dieses Budget sprengen. Zwischen den einzelnen Abschnitten führt der Client weiterhin Aktualisierungen durch. Das vollständige Suchlimit bleibt für 10000-Knoten bestehen.
- timeout wird gezählt, nachdem die Anforderung angenommen wurde, und umfasst nachfolgende Teile der Suche und Neuberechnung. stopOnStuck betrachtet eine funktionierende Suche nicht als feststeckendes Zeichen; Nach Abschluss der Planung werden keine Positionsänderungen mehr berücksichtigt. Der endgültige 1/0 überprüft die tatsächlichen Koordinaten und nicht nur die Bereitschaft des Pfades.
- Das Ergebnis berücksichtigt die lokale Position des Kunden; Eine nachträgliche Serverkorrektur ist weiterhin möglich. Das Ausführen konkurrierender Bewegungsbefehle aus verschiedenen Routinen verändert die Gesamtroute des Charakters.
- Die Einstellungen moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost und moveBetweenTwoCorners wirken sich auf die Leistung aus. Explizite avoidMobiles/openDoors überschreiben die entsprechenden Werte für diesen Aufruf.
- Das Ergebnis 0 gibt keinen Aufschluss über die genaue Ursache. Überprüfen Sie Koordinaten, Verbindung, Ausdauer und Protokoll. Wiederholen Sie die Bewegung nicht endlos ohne WAIT und eine Begrenzung der Versuche.
- Die reale Bridge speichert Auftragskennung, Spieler-/Pathfinder-/Karteninstanzen und Kartenindex. Ein neuer Auftrag, Kontextwechsel oder endgültiger Fehler ergibt 0; nach Koordinatenlesen und letztem callback wird erneut geprüft. Timeout, maxSteps und callback=0 stoppen nur den gespeicherten Auftrag, keine neuere fremde Route. Ein vorübergehendes Blocked bei aktiver Wiederherstellung behält die Zuständigkeit und wartet weiter. Externe Legacy-Bridges ohne IApiMovementOwnershipBridge behalten ihren kompatiblen Mechanismus.
- Der gemeinsame Pathfinder speichert höchstens 8 temporäre Ausschlüsse gerichteter X/Y/Z-Übergänge für 2000 ms, ausschließlich aus abgelehnten Bewegungsschritten des aktiven Auftrags. Drehungen, unbekannte Sequenzen, Resynchronisierung und alte oder fremde Aufträge erzeugen keinen solchen Hinweis. Neue externe Aufträge und ungültiger Karten-/Spielerkontext löschen ihn. Die Suche in geladener Geometrie versucht einen Umweg; sie kennt nicht alle Serverhindernisse. Ohne X/Y/Z-Fortschritt des Spielers sind höchstens 8 interne Neuberechnungen mit mindestens 40 ms Abstand erlaubt. Fehlt ein vollständiger Weg oder ist das Budget erschöpft, endet die Route. Die Koordinatenaufgabe endet nach Abschluss gesendeter Schritte; Mobile-Follow kann nach seiner Wartezeit erneut versuchen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Nachfolgend finden Sie die tatsächliche Kundenkette. Dies ist eine Beschreibung der internen C#-Funktionen und nicht der zusätzlichen BASIC-Befehle. Die Beispiel-Triggerfunktionen, einschließlich GoToPoint und AfterStep, werden in ihrer Gesamtheit im Abschnitt „Beispiele“ deklariert.

#### 1. CompactNewMoveXY

Analysiert die Positionsargumente 5..13. Nimmt das Ziel Z von der aktuellen Position, prüft den Namen callback; fehlende Grenzwerte sind 0, accuracyZ, Standardwert 255.

Überträgt vorbereitete Werte an MoveToCanonical. Dies ist eine interne C#-Methode; Sein Name kann nicht als UO-Befehl aufgerufen werden.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactNewMoveXY`.

#### 2. MoveToCanonical

MoveToCanonical liest LastMovementRequestId nach Annahme durch MoveTo. IsMovementRequestCurrent prüft Kennung/Kontext; aktive Wiederherstellung und Completed sind gültig, endgültiges Blocked/Cancelled/Invalidated nicht. StopMovementRequest prüft Kennung/Kontext vor StopAutoWalkIfRequestGeneration. Ein bereits erreichtes Ziel erzeugt keinen neuen Auftrag.

Die reale Bridge speichert Auftragskennung, Spieler-/Pathfinder-/Karteninstanzen und Kartenindex. Ein neuer Auftrag, Kontextwechsel oder endgültiger Fehler ergibt 0; nach Koordinatenlesen und letztem callback wird erneut geprüft. Timeout, maxSteps und callback=0 stoppen nur den gespeicherten Auftrag, keine neuere fremde Route. Ein vorübergehendes Blocked bei aktiver Wiederherstellung behält die Zuständigkeit und wartet weiter. Externe Legacy-Bridges ohne IApiMovementOwnershipBridge behalten ihren kompatiblen Mechanismus.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MoveToCanonical`.

#### 3. MoveTo

Übergibt Parameter vom Skript-Thread über Invoke an den Spiel-Thread. Erstellt einen Snapshot SetBadLocation/SetBadObject, ruft Pathfinder.WalkTo auf und merkt sich die Routengenerierung für die Besitzerlöschung.

Gibt 1 zurück, wenn WalkTo die Route akzeptiert hat, andernfalls 0. Dies ist ein Zwischenstand: Das Team selbst wartet noch auf die Fertigstellung und Überprüfung des Ziels.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MoveTo`.

#### 4. WalkTo

Akzeptiert Ziel-, Toleranz-, Geh-/Lauf-, Tür-/Ecken-/Charakterregeln, Kosten und Verbote. Lehnt fehlenden Charakter, Lähmungen und unzureichende Ausdauer ab. Stoppt die vorherige Route, löscht die Suche, wählt den Start, speichert die Parameter.

Aufrufe vom Skript, der Schnittstelle, dem Follower und der Serveranforderung umfassen incremental: BeginPathSearch bereitet die Suche vor, AdvancePathSearch führt den ersten Teil durch. true kann auf eine akzeptierte ausstehende Suche hinweisen; Die Bewegung beginnt erst nach einer vollständigen Fahrt. Der alte Synchronmodus C# wird aus Kompatibilitätsgründen mit dem nativen PluginHost beibehalten.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `WalkTo`.

#### 5. ResetSearchNodes

Es gibt keine Argumente. Setzt verwendete Knoten, offene/geschlossene Statusindizes, Prioritätswarteschlange, freie Slots und Pfadlänge zurück.

Es gibt keinen Rückgabewert. Bereits zugewiesene Knotenobjekte werden wiederverwendet; Dies reduziert die Neuzuweisung von Speicher, ändert jedoch nicht den Durchsatz.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ResetSearchNodes`.

#### 6. SetSearchStart

Es gibt keine Argumente. Ruft GetEndPosition ab – die Position nach den bereits in der Warteschlange befindlichen Schritten und die aktuelle Richtung.

Speichert Start X/Y/Z/Richtung und Karte. Bei der Neuberechnung von ProcessAutoWalk wird zunächst darauf gewartet, dass die Warteschlange frei wird. Wenn sich die Startposition oder die Karte zwischen den Abschnitten ändert, beginnt die Suche erneut am aktuellen Punkt.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `SetSearchStart`.

#### 7. FindPath

Akzeptiert maxNodes. Synchroner kompatibler Wrapper: Ruft BeginPathSearch auf, dann AdvancePathSearch bis zum Abschluss. Einfache Clientaufrufe verwenden Chunks über ProcessAutoWalk und rufen diesen Wrapper nicht auf.

true – der vollständige Pfad wird erstellt; false – Pfad nicht innerhalb der Grenzen gefunden. Dieser C#-Modus kann die gesamte Suche in einem Aufruf übernehmen und wird für den bestehenden nativen Plugin-Vertrag gespeichert.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `FindPath`.

#### 8. BeginPathSearch

Akzeptiert allgemeines maxNodes. Löscht das Ergebnisflag, erstellt einen Startknoten mit X/Y/Z/Richtung, legt den Punktestand fest und speichert die aktuelle Suchposition.

Es gibt keinen Rückgabewert: Der Status lautet pending. Wenn der Start bereits innerhalb der X/Y/Z-Toleranzen liegt, werden der Ein-Punkt-Pfad und der Erfolgsstatus sofort gespeichert. Hier werden keine Bewegungspakete gesendet.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `BeginPathSearch`.

#### 9. AdvancePathSearch

Keine Argumente: setzt die gespeicherte Suche fort. Erweitert das maximale 32 des Knotens bis OpenNodes/FindCheapestNode. Nach etwa 1 ms kehrt es zwischen den Erweiterungen zurück und hinterlässt die Warteschlange, die übergeordneten Knoten und den aktuellen Knoten für die nächste Aktualisierung.

Beim Abrufen eines Ziels wird der vollständige Pfad entlang Parent, einschließlich des Starts, wiederhergestellt und als Erfolg markiert. Wenn die Warteschlange oder das Gesamtlimit erschöpft ist, wird ein Fehler markiert. Belässt pending bis zur Fertigstellung. Das Zeitbudget ist weich: Die aktuelle Erweiterung und das Auslesen der Geometrie endet zuerst.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `AdvancePathSearch`.

#### 10. OpenNodes

Akzeptiert den aktuellen PathNode. Versucht acht Richtungen über CanWalk. Ändert die Prüfung die Richtung statt der angeforderten, wird ein solcher Nachbar nicht hinzugefügt.

Ruft für einen gültigen Nachbarn AddNodeToList auf; true bedeutet, dass mindestens ein Add keinen Überlauf gemeldet hat. Dies ist kein Zeichen für das Erreichen des Endziels.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `OpenNodes`.

#### 11. CanWalk

Übernimmt die Richtung und X/Y/Z über den Link. GetNewXY wählt eine benachbarte Zelle aus; CalculateNewZ prüft Höhen und Objekte und berücksichtigt dann Diagonalwinkelregeln.

Gibt die Durchgängigkeit von bool zurück und kann Richtung/Koordinaten ändern. Daher prüfen OpenNodes und ValidatePathLookahead nicht nur true, sondern auch die Übereinstimmung mit der erforderlichen Richtung und dem erforderlichen Punkt.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CanWalk`.

#### 12. GetNewXY

Akzeptiert die numerische Richtung X und Y als Referenz. Fügt gemäß der Richtungstabelle einen Versatz um eine Zelle hinzu.

Änderungen X/Y; sendet nichts an den Server und prüft nicht auf Höhen oder Hindernisse.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `GetNewXY`.

#### 13. CalculateNewZ

Akzeptiert Ziel X/Y, Quelle Z nach Referenz und Richtung. Berücksichtigt die angewendete Zellensperre und den Charaktermodus: normal, tot/GM, fliegend oder Seepferdchen. CalculateMinMaxZ berechnet Auftriebsgrenzen, CreateItemList erfasst Oberflächen und Hindernisse.

Überprüft den zulässigen Abstand und die zulässige Oberfläche, schreibt bei Erfolg das entsprechende Z und gibt true zurück. false bedeutet, dass kein lokaler Pass erlaubt ist; Der Server verfügt möglicherweise über zusätzliche Regeln.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CalculateNewZ`.

#### 14. CalculateMinMaxZ

Ruft die Referenzhöhengrenzen, Koordinaten/Höhe, Richtung und Bewegungsmodus ab. Basierend auf der Ausgangszelle, Flächen und Brücken werden die unteren und oberen Grenzen der Stufe verdeutlicht.

Gibt die berechnete Obergrenze zurück und aktualisiert die Argumente minZ/maxZ; Wenn keine Quellgeometrie vorhanden ist, wird 0 zurückgegeben. Hierbei handelt es sich um eine Hilfsgeometrieberechnung, nicht um eine Etagennummer oder einen vorgefertigten Bewegungsbefehl.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CalculateMinMaxZ`.

#### 15. CreateItemList

Ruft die wiederverwendbare Liste PathObject, Zelle und Bewegungsmodus ab. Sammelt Boden-, statische und geladene Gegenstände/Charaktere mit Höhen- und Durchgangs-, Oberflächen-, Brücken- und Diagonalflaggen.

false – die Quellzelle wurde nicht aus der Karte abgerufen; true - Sammlung ist abgeschlossen, der Inhalt der Liste wird separat geprüft. Filter hängen von Charakterflaggen, tiledata, Durchgangseinstellungen und Türöffnungen ab; Die Funktion lädt nicht die gesamte unbekannte Serverwelt.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CreateItemList`.

#### 16. NodeKey

Empfängt X/Y/Z und Richtung. Erzeugt einen Statusschlüssel für ein Wörterbuch und eine Menge.

Wenn der Wendepreis ungleich Null ist, ändert sich die Richtung; andernfalls lautet die Richtung im Schlüssel 0. Auf diese Weise werden identische Koordinaten mit unterschiedlichen zukünftigen Rotationsstrafen nicht versehentlich kombiniert.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NodeKey`.

#### 17. MovementCost

Ruft den übergeordneten Knoten, die neue Schrittrichtung und den Kantentyp ab. Bei Skripten ist der direkte Schritt 10, der diagonale Schritt ist 14. Wenn sich die Richtung geändert hat, wird moveTurnCost hinzugefügt, innerhalb von WalkTo bis 100000 begrenzt.

Gibt die Kosten einer Kante zurück. Dabei handelt es sich um interne Gewichtseinheiten, nicht um Millisekunden, nicht um die Anzahl der bereits zurückgelegten Schritte und nicht um die Laufgeschwindigkeit.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `MovementCost`.

#### 18. GetGoalDistCost

Erhält einen Kandidatenpunkt. dx=max(0,abs(goalX-X)-accuracy), dy=max(0,abs(goalY-Y)-accuracy). Für Skripte h=(10*max(dx,dy)+4*min(dx,dy))*multiplier/100 mit ganzzahliger Division und Obergrenze.

Wenn Optimized=TRUE, wird moveHeuristicMult verwendet (Standard 93, Minimum 1); Bei FALSE wird 1 verwendet. Die Höhe wird bei der Auswahl eines Ziels und der Passierbarkeit überprüft und nicht zu dieser Heuristik hinzugefügt. Wenn der Wert höher als 100 ist, sind optimale Kosten nicht mehr garantiert.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `GetGoalDistCost`.

#### 19. AddNodeToList

Ruft den Listentyp, die Richtung, X/Y/Z, das übergeordnete Element und den Kantentyp ab. Geschlossene Zustände werden nicht erneut hinzugefügt. Für den offenen Zustand bleibt ein kostengünstigerer g übrig; für einen neuen, weist einen Slot zu oder verwendet ihn wieder. Im geschlossenen Zustand werden Daten an einen stabilen geschlossenen Knoten übertragen.

Speichert Parent und f=g+h und fügt der Warteschlange Priorität hinzu. Gibt den Index -1 zurück, wenn nicht genügend Speicherplatz vorhanden ist. Wörterbuch/Satz ersetzt die lineare Suche über 10000-Zellen.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `AddNodeToList`.

#### 20. FindCheapestNode

Ruft die Mindestpriorität aus der Warteschlange ab und überspringt veraltete Einträge, nachdem ein Slot abgewertet oder wiederverwendet wurde. Überprüft den aktuellen Statusindex.

Schließt den Knoten; Erst jetzt markiert das erreichte Ziel. Gibt den Index eines geschlossenen Knotens oder -1 zurück. Um die beste Route auszuwählen, reicht es nicht aus, ein Ziel unter Nachbarn zu finden.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `FindCheapestNode`.

#### 21. ValidatePathLookahead

Akzeptiert den Pfadindex und die vorhergesagte Position X/Y/Z. Überprüft bis 4 der folgenden Zellen bei Optimized=TRUE, eine bei FALSE, und ruft nacheinander CanWalk auf.

true – alle überprüften Richtungen und X/Y/Z stimmten mit dem Plan überein; false – muss neu berechnet werden. Hierbei wird ein Teil eines bereits erstellten Pfads getestet, anstatt die Reichweite des gesamten Ziels einzuschränken.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ValidatePathLookahead`.

#### 22. NotifyWalkDenied

Erhält den gespeicherten StepInfo vor dem Leeren der Warteschlange. Nur ein abgelehnter Bewegungsschritt des aktuellen Auftrags und desselben Spielers/der Karte speichert einen gerichteten XYZ-Übergang für 2000 ms in höchstens 8 Einträgen. Setzt bei AutoWalking _replanRequested; Suche und Schrittversand folgen später.

```csharp
if (AutoWalking)
    _replanRequested = true;
```

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NotifyWalkDenied`.

#### 23. RebuildPathFromCurrentPosition

Lehnt einen fehlenden Spieler oder 8 Versuche ohne X/Y/Z-Fortschritt ab. Behält Ziel/Regeln, setzt die Suche zurück, aktualisiert den Start, erhöht den Zähler und wartet mindestens 40 ms vor der nächsten Neuberechnung. true nimmt eine portionsweise Suche an, bestätigt keinen vollständigen Weg; false lehnt den Neuaufbau oder die synchrone Suche ab.

true nimmt eine portionsweise Suche an, bestätigt keinen vollständigen Weg; false lehnt den Neuaufbau oder die synchrone Suche ab.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `RebuildPathFromCurrentPosition`.

#### 24. ProcessAutoWalk

Überprüft die Anwesenheit des Charakters, die Verbindung/Ausdauer, die Relevanz des Starts und der Karte; Bei der Neuberechnung wird auf das Ende der Warteschlange und cooldown gewartet. Führt einen Teil einer unvollständigen Suche durch. Bis der Pfad fertig ist, werden keine Schritte gesendet. Dann respektiert es den Grenzwert Walker, richtet den Index auf GetEndPosition aus und ruft ValidatePathLookahead auf.

Wenn openDoors versucht, die nächste Tür über TryOpenDoor zu öffnen, dann tut dies Player.Walk. Ein lokaler Schrittfehler erfordert eine Neuberechnung. Diese Prozedur wird vom Client bei Updates aufgerufen; Es entsteht keine Endlosschleife beim Versenden von Paketen.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ProcessAutoWalk`.

#### 25. InvokeStepCallback

Ruft den Zeichenfolgennamen der Skriptfunktion und das notierte X/Y/Z ab. Beschwört runtime.CallSubrutineValues mit drei Integer; Koordinaten behalten den numerischen Typ bei, sodass x-startX und Höhenvergleich ohne String-Konvertierung funktionieren.

Unit oder ein numerisches Ergebnis ungleich Null bedeutet „Fortfahren“; 0 - Stopp. Callback wird aufgerufen, nachdem eine Änderung festgestellt wurde, und es kann nicht garantiert werden, dass es nach jedem Netzwerkpaket aufgerufen wird. Der vollständige Code für AfterStep ist im Beispielbefehl angegeben.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `InvokeStepCallback`.

#### 26. StopAutoWalk

Stoppt den automatischen Pfad und die unvollständige Suche, ändert die Generierung, löscht Parameter, Verbote und das Neuberechnungsflag. Nachfolgende Aktualisierungen können eine abgebrochene Suche nicht fortsetzen.

Ruft Schritte nicht ab, die bereits an den Server gesendet wurden. Daher ist das Stoppen der Anfrage nicht gleichbedeutend mit einem sofortigen Rollback der Position.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalk`.

#### 27. StopAutoWalkIfGeneration

Ruft die gespeicherte Routengenerierungsnummer ab.

Stoppt den Pfad nur, wenn die Generation übereinstimmt. Durch das Abbrechen eines alten Skripts wird die neue Route des anderen Besitzers nicht abgebrochen.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalkIfGeneration`.

#### 28. IsMovementRequestCurrent

MoveToCanonical liest LastMovementRequestId nach Annahme durch MoveTo. IsMovementRequestCurrent prüft Kennung/Kontext; aktive Wiederherstellung und Completed sind gültig, endgültiges Blocked/Cancelled/Invalidated nicht. StopMovementRequest prüft Kennung/Kontext vor StopAutoWalkIfRequestGeneration. Ein bereits erreichtes Ziel erzeugt keinen neuen Auftrag.

Die reale Bridge speichert Auftragskennung, Spieler-/Pathfinder-/Karteninstanzen und Kartenindex. Ein neuer Auftrag, Kontextwechsel oder endgültiger Fehler ergibt 0; nach Koordinatenlesen und letztem callback wird erneut geprüft. Timeout, maxSteps und callback=0 stoppen nur den gespeicherten Auftrag, keine neuere fremde Route. Ein vorübergehendes Blocked bei aktiver Wiederherstellung behält die Zuständigkeit und wartet weiter. Externe Legacy-Bridges ohne IApiMovementOwnershipBridge behalten ihren kompatiblen Mechanismus.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsMovementRequestCurrent`.

#### 29. StopMovementRequest

MoveToCanonical liest LastMovementRequestId nach Annahme durch MoveTo. IsMovementRequestCurrent prüft Kennung/Kontext; aktive Wiederherstellung und Completed sind gültig, endgültiges Blocked/Cancelled/Invalidated nicht. StopMovementRequest prüft Kennung/Kontext vor StopAutoWalkIfRequestGeneration. Ein bereits erreichtes Ziel erzeugt keinen neuen Auftrag.

Die reale Bridge speichert Auftragskennung, Spieler-/Pathfinder-/Karteninstanzen und Kartenindex. Ein neuer Auftrag, Kontextwechsel oder endgültiger Fehler ergibt 0; nach Koordinatenlesen und letztem callback wird erneut geprüft. Timeout, maxSteps und callback=0 stoppen nur den gespeicherten Auftrag, keine neuere fremde Route. Ein vorübergehendes Blocked bei aktiver Wiederherstellung behält die Zuständigkeit und wartet weiter. Externe Legacy-Bridges ohne IApiMovementOwnershipBridge behalten ihren kompatiblen Mechanismus.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `StopMovementRequest`.

Die Optimierungen hier haben eine bestimmte Bedeutung: Prioritätswarteschlange, Statusindizes, Wiederverwendung von Knoten, Überprüfung benachbarter Zellen und begrenzte Neuberechnung. Sie erhöhen nicht die vom Server zugelassene Geschwindigkeit. Bei den Schiebereglern für die manuelle Mausbewegung handelt es sich um einen anderen Mechanismus. Optimized und moveHeuristicMult ersetzen diese Schieber nicht.


## Beispiele

### Gehen Sie zum nächsten Punkt und überprüfen Sie das Ergebnis

```vb
# Gehen Sie zum nächsten Punkt und überprüfen Sie das Ergebnis
#
# Bewegt den Charakter zu X/Y, wartet auf das Ende und prüft die Zielerreichung; unterstützt
# zusätzliche Einschränkungen und callback.
#
# Integer 1 – am Ende der Prüfung liegt das Zeichen innerhalb der angegebenen Toleranz X/Y/Z, einschließlich wann
# war schon vor dem Anruf da. Integer 0 – ungültige Koordinaten, Startfehler, unerreichter Punkt
# oder eine ausgelöste Stoppbedingung. Dies ist nicht die Anzahl der Schritte oder serial; bei Notstornierung
# Der Vorgang wird abgebrochen, anstatt normalerweise 0 zurückzugeben.

SUB Main()
    # x/y – Weltziel; Optimized=TRUE, Accuracy=0 erfordern genaue X/Y, Running=FALSE-Sets
    # gehen.
    # ok - Integer 1 oder 0 und nicht die Anzahl der übergebenen Zellen. Das Ziel muss aktuell verfügbar sein
    # Karte.

    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    VAR ok = UO.NewMoveXY(x, y, TRUE, 0, FALSE)
    IF ok THEN
        UO.Print('Destination reached')
    ELSE
        UO.Print('Destination not reached')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- x/y – Weltziel; Optimized=TRUE, Accuracy=0 erfordern genaues Gehen. X/Y, Running=FALSE setzt Gehen.
- ok - Integer 1 oder 0 und nicht die Anzahl der übergebenen Zellen. Das Ziel muss auf der aktuellen Karte verfügbar sein.

### Laufen mit Zeit- und Distanzlimits

```vb
# Laufen mit Zeit- und Distanzlimits
#
# Bewegt den Charakter zu X/Y, wartet auf das Ende und prüft die Zielerreichung; unterstützt
# zusätzliche Einschränkungen und callback.
#
# Integer 1 – am Ende der Prüfung liegt das Zeichen innerhalb der angegebenen Toleranz X/Y/Z, einschließlich wann
# war schon vor dem Anruf da. Integer 0 – ungültige Koordinaten, Startfehler, unerreichter Punkt
# oder eine ausgelöste Stoppbedingung. Dies ist nicht die Anzahl der Schritte oder serial; bei Notstornierung
# Der Vorgang wird abgebrochen, anstatt normalerweise 0 zurückzugeben.

SUB Main()
    # 1445/1690 ist ein Beispiel für ein Ziel; Accuracy=1 ermöglicht das Anhalten in der Nähe. Running=TRUE. StepCallback=0
    # deaktiviert callback.
    # timeout=5000 ms; maxSteps=100 beobachtete Bewegungen; maxDistance=30 wird anhand des Originals überprüft
    # Punkte.
    # AccuracyZ=255 erfordert keinen Boden; avoidMobiles=TRUE, openDoors=TRUE, stopOnStuck=TRUE umfassen
    # diese Bedingungen.

    VAR ok = UO.NewMoveXY(1445, 1690, TRUE, 1, TRUE, 0, 5000, 100, 30, 255, TRUE, TRUE, TRUE)
    UO.Print('Move result: ' + STR(ok))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 1445/1690 ist ein Beispiel für ein Ziel; Accuracy=1 ermöglicht das Anhalten in der Nähe. Running=TRUE. StepCallback=0 deaktiviert callback.
- timeout=5000 ms; maxSteps=100 beobachtete Bewegungen; maxDistance=30 wird vom Startpunkt aus geprüft.
- AccuracyZ=255 erfordert keinen Boden; avoidMobiles=TRUE, openDoors=TRUE, stopOnStuck=TRUE umfassen diese Bedingungen.

### Testen Sie Ihre Ausdauer in callback

```vb
# Testen Sie Ihre Ausdauer in callback
#
# Bewegt den Charakter zu X/Y, wartet auf das Ende und prüft die Zielerreichung; unterstützt
# zusätzliche Einschränkungen und callback.
#
# Integer 1 – am Ende der Prüfung liegt das Zeichen innerhalb der angegebenen Toleranz X/Y/Z, einschließlich wann
# war schon vor dem Anruf da. Integer 0 – ungültige Koordinaten, Startfehler, unerreichter Punkt
# oder eine ausgelöste Stoppbedingung. Dies ist nicht die Anzahl der Schritte oder serial; bei Notstornierung
# Der Vorgang wird abgebrochen, anstatt normalerweise 0 zurückzugeben.

SUB AfterStep(x, y, z)
    UO.Print('Position: ' + STR(x) + ',' + STR(y) + ',' + STR(z))
    RETURN UO.Stamina > 10
END SUB

SUB Main()
    # StepCallback="AfterStep" empfängt drei Koordinaten. RETURN 0 bei Stamina<=10 stoppt
    # Bewegung; ein Wert ungleich Null wird fortgesetzt.
    # timeout=5000 ms begrenzt die Wartezeit. Callback wird aufgerufen, nachdem eine Änderung festgestellt wurde, nicht
    # garantiert für jeden Netzwerkschritt; Machen Sie keine lange Wartezeit oder eine neue Route.

    VAR ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), TRUE, 0, FALSE, 'AfterStep', 5000)
    UO.Print('Move result: ' + STR(ok))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- StepCallback="AfterStep" empfängt drei Koordinaten. RETURN 0 bei Stamina<=10 bleibt stehen; ein Wert ungleich Null wird fortgesetzt.
- timeout=5000 ms begrenzt die Wartezeit. Callback wird aufgerufen, nachdem eine Änderung festgestellt wurde, und ist nicht bei jedem Netzwerkschritt garantiert; Machen Sie keine lange Wartezeit oder eine neue Route.

### GoToPoint: vollständiger Hilfsfunktionscode und Main

```vb
# GoToPoint wird in diesem Skript deklariert; Dies ist kein integrierter Befehl UO.
# Kopieren Sie das GESAMTE Beispiel nach .sc: Die Funktion und Main werden zusammen benötigt.
# Aufrufkette: Main -> GoToPoint -> integrierter UO.NewMoveXY.
# In diesem Beispiel gibt es keine weiteren versteckten Funktionen oder Include-Dateien.

# x, y: Weltkoordinaten des Ziels, 0..65535.
# accuracy: Toleranz nach X/Y in Zellen; NewMoveXY beschränkt es auf 0..20.
# running: TRUE – Laufen, FALSE – Gehen.
# Rückgabe: 1 = TRUE – Ziel in Toleranz; 0 = FALSE – das Ziel wurde nicht erreicht.
FUNCTION GoToPoint(x, y, accuracy, running)
    # 1. Wir bereiten zusätzliche Parameter NewMoveXY vor.
    VAR optimized = TRUE
    # callback=0: Die Benutzerfunktion wird nach den Schritten nicht aufgerufen.
    VAR callback = 0
    # timeout – 8000 ms Wartezeit nach Annahme der Route.
    VAR timeout = 8000
    # Grenze der beobachteten Positionsänderungen, kein genauer Zellenzähler.
    VAR maxSteps = 100

    # 2. Der integrierte Befehl erstellt die Route und führt sie aus.
    # Sollte es ein Hindernis geben, kann sie es aus der aktuellen Position neu berechnen.
    # Dieser Aufruf wartet auf ein Ergebnis. Der gesamte A* wird hier nicht umgeschrieben.
    VAR reached = UO.NewMoveXY(x, y, optimized, accuracy, running, callback, timeout, maxSteps)

    # 3. Wir übertragen die empfangenen 1/0 ohne wiederholte Bewegung zurück an Main.
    RETURN reached
END FUNCTION

SUB Main()
    # Trainingsziel: drei Zellen östlich auf der aktuellen Karte.
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    # accuracy=0 erfordert die Ausführung exakter X/Y- und TRUE-Anfragen.
    VAR reached = GoToPoint(x, y, 0, TRUE)

    # = TRUE entspricht = 1. Zur Negation: = FALSE oder = 0.
    IF reached = TRUE THEN
        UO.Print('Destination reached')
    ELSE
        UO.Print('Destination not reached')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- GoToPoint ist nur für dieses Beispiel eine Hilfsfunktion. Seine vier Parameter x/y/accuracy/running sind oben beschrieben: FUNCTION; Der gesamte Funktionskörper befindet sich im selben kopierten Block.
- Main berechnet das Ziel und ruft GoToPoint auf. Es fügt optimized=TRUE, callback=0, timeout=8000 und maxSteps=100 hinzu, ruft NewMoveXY einmal auf und übergibt das zurückgegebene Integer zurück an Main.
- NewMoveXY ist ein integrierter Client-Befehl. Die Suche nach A*, die Durchgängigkeitsprüfung und die Verarbeitung von Serverschritten werden im Client implementiert und nicht in zusätzlichen versteckten Prozeduren dieses Skripts.
- In diesem Beispiel ist callback deaktiviert. Wenn ein anderes Beispiel den Namen callback angibt oder eine zusätzliche Skriptfunktion aufruft, muss auch deren Definition vollständig angegeben werden.
- IF reached = TRUE und IF reached = 1 prüfen den Erfolg gleichermaßen. FALSE und 0 - negatives Ergebnis. Abort bricht die Ausführung ab und ist nicht erforderlich, um FALSE zurückzugeben.

### So werden Eintritt und Kosten berechnet: vollständiges Schulungsskript

```vb
# manual-check: movement-cost
# Hierbei handelt es sich um Trainingsberechnungen, die auf den Formeln des Kunden basieren, nicht auf dem zweiten A*.
# Die folgenden Funktionen bewegen den Charakter NICHT und prüfen NICHT die Karte.
# Sie erläutern die einzelnen Aktionen innerhalb des integrierten NewMoveXY.

# Toleranzprüfung von MoveToCanonical.
# x/y/z – beobachteter Punkt; goalX/goalY/goalZ – Ziel.
# accuracy: 0..20, accuracyZ: 0..255; hier sind sie bereits vorbereitet.
# Rückgabe: 1=TRUE nur, wenn alle drei Einschränkungen erfüllt sind.
FUNCTION DestinationReached(x, y, z, goalX, goalY, goalZ, accuracy, accuracyZ)
    RETURN ABS(goalX-x) <= accuracy AND ABS(goalY-y) <= accuracy AND ABS(goalZ-z) <= accuracyZ
END FUNCTION

# Formel Pathfinder.GetGoalDistCost für Skriptbewegung.
# multiplier: mindestens 1; Optimized=TRUE nimmt moveHeuristicMult,
# Standard 93. Optimized=FALSE sendet hier 1.
# Bei der Rückerstattung handelt es sich um eine vollständige Schätzung der verbleibenden Kosten, NICHT um die Anzahl der Schritte.
FUNCTION GoalEstimate(x, y, goalX, goalY, accuracy, multiplier)
    VAR dx = ABS(goalX-x)-accuracy
    VAR dy = ABS(goalY-y)-accuracy
    IF dx < 0 THEN
        dx = 0
    END IF
    IF dy < 0 THEN
        dy = 0
    END IF
    VAR larger = dx
    VAR smaller = dy
    IF dy > dx THEN
        larger = dy
        smaller = dx
    END IF
    # Gerader Schritt: 10; Diagonale: 14, daher der Zusatz 4.
    # 10.0 und 4.0 verhindern, dass die 32-Bit-Ganzzahl überläuft.
    VAR estimate = (10.0*larger + 4.0*smaller)*multiplier/100.0
    # Die gleiche Einschränkung der Bewertung von oben wie innerhalb des Clients.
    # Beschränken Sie Decimal auf FIX: FIX gibt Integer zurück und prüft auf Überlauf.
    IF estimate > 1073741823 THEN
        RETURN 1073741823
    END IF
    # Nach der Einschränkung verwirft FIX den Bruchteil sicher.
    RETURN FIX(estimate)
END FUNCTION

# Formel Pathfinder.MovementCost für eine Kante der Route.
# Richtungen: 0..7; diagonal: TRUE/FALSE; turnCost: 0..100000.
# Rückgabe – Kosten der Rippe. Laufen beschleunigt diese Formel nicht.
FUNCTION EdgeCost(previousDirection, nextDirection, diagonal, turnCost)
    VAR cost = 10
    IF diagonal THEN
        cost = 14
    END IF
    IF previousDirection <> nextDirection THEN
        cost = cost + turnCost
    END IF
    RETURN cost
END FUNCTION

SUB Main()
    # (10,10) -> (15,13), accuracy=1: dx=4, dy=2.
    # h = FIX((10*4+4*2)*93/100) = 44.
    VAR estimate = GoalEstimate(10, 10, 15, 13, 1, 93)
    # Rotation 0->1, Diagonale und Strafe 10: 14+10=24.
    VAR edge = EdgeCost(0, 1, TRUE, 10)
    # Zelle (14,12,20) in Zieltoleranz (15,13,20).
    VAR reached = DestinationReached(14, 12, 20, 15, 13, 20, 1, 0)
    UO.Print('Estimate=44: ' + STR(estimate))
    UO.Print('Edge cost=24: ' + STR(edge))
    UO.Print('Reached=1: ' + STR(reached))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das gesamte Beispiel ist in sich abgeschlossen: DestinationReached, GoalEstimate, EdgeCost und Main werden in einem Block deklariert. ABS/FIX/STR und UO.Print sind registrierte Funktionen von runtime.
- DestinationReached empfängt acht Parameter und zeigt eine genaue Toleranzprüfung. Das Zusammentreffen von X/Y mit einem anderen Z ergibt kein TRUE, wenn die Höhenabweichung accuracyZ übersteigt.
- GoalEstimate erhält X/Y-Kandidaten, X/Y-Ziele, vorbereitete Toleranz und Multiplikator. Entfernt die bereits erlaubte Toleranz, berechnet den Kostenvoranschlag in Decimal, begrenzt ihn auf 1073741823 und verwirft erst dann den Bruchteil über FIX. Die Reihenfolge ist wichtig: FIX vor dem Grenzwert kann einen Integer-Überlauffehler verursachen. Dies ist eine h-Heuristik, keine vollständige Pfadberechnung: Hier gibt es keine wirklichen Hindernisse.
- EdgeCost erhält zwei Richtungen, ein Diagonalzeichen und einen vorbereiteten Wendepreis. Bei einem Richtungswechsel wird eine Strafe hinzugefügt. Im Client betragen die Gesamtkosten des Kandidaten f = g + h, wobei g die Summe der durchlaufenen Kanten ist.
- Main verwendet bedingte Zahlen, sodass das Beispiel ohne Route und Serverobjekte untersucht werden kann. Die Ausgabe sollte 44, 24 und 1 anzeigen. Es öffnet nichts und sendet keine Bewegungsbefehle.
- Die Vereinfachung beschränkt sich offensichtlich auf drei Formeln. Es gibt kein Kartenlesen, keine A*-Warteschlange, keine Serverbestätigung oder Neuberechnung. Ihre tatsächlichen internen Funktionen werden im Abschnitt „Verhalten“ besprochen; Vervollständigen Sie die Route selbst über NewMoveXY.

## Normale Bewegungsgeschwindigkeit

Mindestabstand zwischen Schritten: zu Fuß — Gehen 400 ms, Laufen 200 ms; beritten — Gehen 200 ms, Laufen 100 ms.

Dies sind Client-Grenzen, keine automatisch erkannten Shard-Einstellungen. Server-Geschwindigkeitsmodi und Flug werden gesondert berücksichtigt. Skripttimer können verlangsamen, diese Grenzen aber nicht unterschreiten.

Schritte, Routen, Follow, Maus/Tastatur und Karte teilen die Warteschlange der Figur. Routenwechsel, Drehung oder serverseitige Positionskorrektur löschen die verbleibende Pause nach einer Schrittanfrage nicht. Nach einer Verzögerung werden keine beschleunigten Schritte nachgeholt. Bestätigungen, Hindernisse und schlechte Verbindung können die Bewegung verlangsamen.

---

[ru](API-UO-NewMoveXY) · [en](API-UO-NewMoveXY-en) · [uk](API-UO-NewMoveXY-uk) · [de](API-UO-NewMoveXY-de) · [fr](API-UO-NewMoveXY-fr) · [it](API-UO-NewMoveXY-it) · [es](API-UO-NewMoveXY-es) · [zh-tw](API-UO-NewMoveXY-zh-tw) · [ja](API-UO-NewMoveXY-ja) · [ko](API-UO-NewMoveXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
