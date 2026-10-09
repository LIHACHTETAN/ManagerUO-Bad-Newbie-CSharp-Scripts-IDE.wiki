# UO.MoveXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Verschiebt das Zeichen mit fünf erforderlichen Parametern nach X/Y und wartet auf das Ergebnis.

## Genaue Syntax

```text
UO.MoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any) -> Any
```

## Parameter

- `Xdst` — Zielweltkoordinate X, 0..65535. Dies ist nicht serial und keine Position innerhalb eines Gumps.
- `x` — Zielweltkoordinate X, 0..65535. Dies ist nicht serial und keine Position innerhalb eines Gumps.
- `Ydst` — Zielweltkoordinate Y, 0..65535.
- `y` — Zielweltkoordinate Y, 0..65535.
- `Optimized` — TRUE – normaler Modus zum Suchen und Überprüfen des Pfads vorwärts; FALSE – reduzierte Heuristik und Prüfung des nächsten Schritts. FALSE deaktiviert die Hindernisvermeidung nicht.
- `Accuracy` — Toleranz für X und Y in Zellen: Beide Abweichungen müssen hineinpassen. Der Wert ist auf den Bereich 0..20 begrenzt; 0 erfordert genau X/Y.
- `Running` — TRUE/1 – Anforderung ausführen, FALSE/0 – Schritt. Es bestehen weiterhin Verzögerungen bei der Serverbewegung. Es ist kein Geschwindigkeitsmultiplikator.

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
- Beim Aufruf wird das Ziel Z übernommen, Toleranz Z=255. Für zusätzliche Einschränkungen verwenden Sie NewMoveXY; um die Höhe auszuwählen - MoveXYZ.
- Die reale Bridge speichert Auftragskennung, Spieler-/Pathfinder-/Karteninstanzen und Kartenindex. Ein neuer Auftrag, Kontextwechsel oder endgültiger Fehler ergibt 0; nach Koordinatenlesen und letztem callback wird erneut geprüft. Timeout, maxSteps und callback=0 stoppen nur den gespeicherten Auftrag, keine neuere fremde Route. Ein vorübergehendes Blocked bei aktiver Wiederherstellung behält die Zuständigkeit und wartet weiter. Externe Legacy-Bridges ohne IApiMovementOwnershipBridge behalten ihren kompatiblen Mechanismus.
- Der gemeinsame Pathfinder speichert höchstens 8 temporäre Ausschlüsse gerichteter X/Y/Z-Übergänge für 2000 ms, ausschließlich aus abgelehnten Bewegungsschritten des aktiven Auftrags. Drehungen, unbekannte Sequenzen, Resynchronisierung und alte oder fremde Aufträge erzeugen keinen solchen Hinweis. Neue externe Aufträge und ungültiger Karten-/Spielerkontext löschen ihn. Die Suche in geladener Geometrie versucht einen Umweg; sie kennt nicht alle Serverhindernisse. Ohne X/Y/Z-Fortschritt des Spielers sind höchstens 8 interne Neuberechnungen mit mindestens 40 ms Abstand erlaubt. Fehlt ein vollständiger Weg oder ist das Budget erschöpft, endet die Route. Die Koordinatenaufgabe endet nach Abschluss gesendeter Schritte; Mobile-Follow kann nach seiner Wartezeit erneut versuchen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Nachfolgend finden Sie die tatsächliche Kundenkette. Dies ist eine Beschreibung der internen C#-Funktionen und nicht der zusätzlichen BASIC-Befehle. Die Beispiel-Triggerfunktionen, einschließlich GoToPoint und AfterStep, werden in ihrer Gesamtheit im Abschnitt „Beispiele“ deklariert.

#### 1. ExecuteClientApiCompatibility

Der Zweig MoveXY analysiert die fünf Argumente X/Y/Optimized/Accuracy/Running; Die lokale Funktion MoveTo leitet sie zu MoveToCanonical mit dem aktuellen Z und accuracyZ=255.

Überträgt vorbereitete Werte an MoveToCanonical. Dies ist eine interne C#-Methode; Sein Name kann nicht als UO-Befehl aufgerufen werden.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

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

#### 25. StopAutoWalk

Stoppt den automatischen Pfad und die unvollständige Suche, ändert die Generierung, löscht Parameter, Verbote und das Neuberechnungsflag. Nachfolgende Aktualisierungen können eine abgebrochene Suche nicht fortsetzen.

Ruft Schritte nicht ab, die bereits an den Server gesendet wurden. Daher ist das Stoppen der Anfrage nicht gleichbedeutend mit einem sofortigen Rollback der Position.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalk`.

#### 26. StopAutoWalkIfGeneration

Ruft die gespeicherte Routengenerierungsnummer ab.

Stoppt den Pfad nur, wenn die Generation übereinstimmt. Durch das Abbrechen eines alten Skripts wird die neue Route des anderen Besitzers nicht abgebrochen.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalkIfGeneration`.

#### 27. IsMovementRequestCurrent

MoveToCanonical liest LastMovementRequestId nach Annahme durch MoveTo. IsMovementRequestCurrent prüft Kennung/Kontext; aktive Wiederherstellung und Completed sind gültig, endgültiges Blocked/Cancelled/Invalidated nicht. StopMovementRequest prüft Kennung/Kontext vor StopAutoWalkIfRequestGeneration. Ein bereits erreichtes Ziel erzeugt keinen neuen Auftrag.

Die reale Bridge speichert Auftragskennung, Spieler-/Pathfinder-/Karteninstanzen und Kartenindex. Ein neuer Auftrag, Kontextwechsel oder endgültiger Fehler ergibt 0; nach Koordinatenlesen und letztem callback wird erneut geprüft. Timeout, maxSteps und callback=0 stoppen nur den gespeicherten Auftrag, keine neuere fremde Route. Ein vorübergehendes Blocked bei aktiver Wiederherstellung behält die Zuständigkeit und wartet weiter. Externe Legacy-Bridges ohne IApiMovementOwnershipBridge behalten ihren kompatiblen Mechanismus.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsMovementRequestCurrent`.

#### 28. StopMovementRequest

MoveToCanonical liest LastMovementRequestId nach Annahme durch MoveTo. IsMovementRequestCurrent prüft Kennung/Kontext; aktive Wiederherstellung und Completed sind gültig, endgültiges Blocked/Cancelled/Invalidated nicht. StopMovementRequest prüft Kennung/Kontext vor StopAutoWalkIfRequestGeneration. Ein bereits erreichtes Ziel erzeugt keinen neuen Auftrag.

Die reale Bridge speichert Auftragskennung, Spieler-/Pathfinder-/Karteninstanzen und Kartenindex. Ein neuer Auftrag, Kontextwechsel oder endgültiger Fehler ergibt 0; nach Koordinatenlesen und letztem callback wird erneut geprüft. Timeout, maxSteps und callback=0 stoppen nur den gespeicherten Auftrag, keine neuere fremde Route. Ein vorübergehendes Blocked bei aktiver Wiederherstellung behält die Zuständigkeit und wartet weiter. Externe Legacy-Bridges ohne IApiMovementOwnershipBridge behalten ihren kompatiblen Mechanismus.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `StopMovementRequest`.

Die Optimierungen hier haben eine bestimmte Bedeutung: Prioritätswarteschlange, Statusindizes, Wiederverwendung von Knoten, Überprüfung benachbarter Zellen und begrenzte Neuberechnung. Sie erhöhen nicht die vom Server zugelassene Geschwindigkeit. Bei den Schiebereglern für die manuelle Mausbewegung handelt es sich um einen anderen Mechanismus. Optimized und moveHeuristicMult ersetzen diese Schieber nicht.


## Beispiele

### Genauer Punkt zu Fuß

```vb
# Genauer Punkt zu Fuß
#
# Verschiebt das Zeichen mit fünf erforderlichen Parametern nach X/Y und wartet auf das Ergebnis.
#
# Integer 1 – am Ende der Prüfung liegt das Zeichen innerhalb der angegebenen Toleranz X/Y/Z, einschließlich wann
# war schon vor dem Anruf da. Integer 0 – ungültige Koordinaten, Startfehler, unerreichter Punkt
# oder eine ausgelöste Stoppbedingung. Dies ist nicht die Anzahl der Schritte oder serial; bei Notstornierung
# Der Vorgang wird abgebrochen, anstatt normalerweise 0 zurückzugeben.

SUB Main()
    # Xdst – zwei Zellen östlich; Ydst ändert sich nicht.
    # Optimized=TRUE, Accuracy=0, Running=FALSE. Der Aufruf gibt das Ergebnis zurück, wenn er abgeschlossen ist.

    VAR ok = UO.MoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE)
    UO.Print(STR(ok))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Xdst – zwei Zellen östlich; Ydst ändert sich nicht.
- Optimized=TRUE, Accuracy=0, Running=FALSE. Der Aufruf gibt das Ergebnis zurück, wenn er abgeschlossen ist.

### Nähern Sie sich dem Objekt

```vb
# Nähern Sie sich dem Objekt
#
# Verschiebt das Zeichen mit fünf erforderlichen Parametern nach X/Y und wartet auf das Ergebnis.
#
# Integer 1 – am Ende der Prüfung liegt das Zeichen innerhalb der angegebenen Toleranz X/Y/Z, einschließlich wann
# war schon vor dem Anruf da. Integer 0 – ungültige Koordinaten, Startfehler, unerreichter Punkt
# oder eine ausgelöste Stoppbedingung. Dies ist nicht die Anzahl der Schritte oder serial; bei Notstornierung
# Der Vorgang wird abgebrochen, anstatt normalerweise 0 zurückzugeben.

SUB Main()
    # Xdst/Ydst werden vom ausgewählten Objekt gelesen; Es muss ein Objekt der Welt sein, kein Objekt im Inneren
    # Behälter.
    # Accuracy=1 ermöglicht es Ihnen, in der Nähe zu stehen; Running=TRUE. Höhen sind nicht auf diese Herausforderung beschränkt.

    IF UO.Exists('lasttarget') THEN
        VAR ok = UO.MoveXY(UO.GetX('lasttarget'), UO.GetY('lasttarget'), TRUE, 1, TRUE)
        UO.Print('Approach result: ' + STR(ok))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Xdst/Ydst werden vom ausgewählten Objekt gelesen; Es muss ein Objekt der Welt sein, kein Objekt innerhalb des Containers.
- Accuracy=1 ermöglicht es Ihnen, in der Nähe zu stehen; Running=TRUE. Höhen sind nicht auf diese Herausforderung beschränkt.

### Vorübergehend Mindestausdauer einstellen

```vb
# Vorübergehend Mindestausdauer einstellen
#
# Verschiebt das Zeichen mit fünf erforderlichen Parametern nach X/Y und wartet auf das Ergebnis.
#
# Integer 1 – am Ende der Prüfung liegt das Zeichen innerhalb der angegebenen Toleranz X/Y/Z, einschließlich wann
# war schon vor dem Anruf da. Integer 0 – ungültige Koordinaten, Startfehler, unerreichter Punkt
# oder eine ausgelöste Stoppbedingung. Dies ist nicht die Anzahl der Schritte oder serial; bei Notstornierung
# Der Vorgang wird abgebrochen, anstatt normalerweise 0 zurückzugeben.

SUB Main()
    # Ersetzen Sie das Ziel 1445/1690 durch Ihr eigenes. Die Ausdauerschwelle wird durch eine separate Einstellung festgelegt, nicht durch die sechste
    # Parameter MoveXY.
    # Nach einer normalen Rückgabe wird der ursprüngliche Wert wiederhergestellt. Im Falle einer Notfallunterbrechung
    # weitere Zeilen werden nicht ausgeführt.

    VAR previous = UO.moveCheckStamina()
    UO.moveCheckStamina(15)
    VAR ok = UO.MoveXY(1445, 1690, TRUE, 0, FALSE)
    UO.moveCheckStamina(previous)
    UO.Print(STR(ok))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ersetzen Sie das Ziel 1445/1690 durch Ihr eigenes. Der Ausdauerschwellenwert wird durch eine separate Einstellung festgelegt, nicht durch den sechsten Parameter MoveXY.
- Nach einer normalen Rückgabe wird der ursprüngliche Wert wiederhergestellt. Bei einem Abbruch werden keine weiteren Zeilen ausgeführt.

## Normale Bewegungsgeschwindigkeit

Mindestabstand zwischen Schritten: zu Fuß — Gehen 400 ms, Laufen 200 ms; beritten — Gehen 200 ms, Laufen 100 ms.

Dies sind Client-Grenzen, keine automatisch erkannten Shard-Einstellungen. Server-Geschwindigkeitsmodi und Flug werden gesondert berücksichtigt. Skripttimer können verlangsamen, diese Grenzen aber nicht unterschreiten.

Schritte, Routen, Follow, Maus/Tastatur und Karte teilen die Warteschlange der Figur. Routenwechsel, Drehung oder serverseitige Positionskorrektur löschen die verbleibende Pause nach einer Schrittanfrage nicht. Nach einer Verzögerung werden keine beschleunigten Schritte nachgeholt. Bestätigungen, Hindernisse und schlechte Verbindung können die Bewegung verlangsamen.

---

[ru](API-UO-MoveXY) · [en](API-UO-MoveXY-en) · [uk](API-UO-MoveXY-uk) · [de](API-UO-MoveXY-de) · [fr](API-UO-MoveXY-fr) · [it](API-UO-MoveXY-it) · [es](API-UO-MoveXY-es) · [zh-tw](API-UO-MoveXY-zh-tw) · [ja](API-UO-MoveXY-ja) · [ko](API-UO-MoveXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
