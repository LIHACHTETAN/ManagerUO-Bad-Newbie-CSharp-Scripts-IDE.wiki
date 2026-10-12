[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# Laufzeit API – Bewegungsbefehle

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-addstep"></a>
### [UO.AddStep](DE-UO-Topic-movement#uo-addstep)

[Bewegung](DE-UO-Topic-movement)

Fügt die übergebenen Werte zur gleichnamigen Kompatibilitätsliste für die aktuelle Laufzeit hinzu. Elemente werden über |; serialisiert. Dies ist eine Änderung der lokalen Liste, keine eigenständige Spielaktion.

<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](DE-UO-Topic-movement#uo-cancelmove)

[Bewegung](DE-UO-Topic-movement)

Verhindert weitere Bewegungen durch den Skriptmanager. CancelMove ruft den gleichen Pfad auf wie MoveOff. Für nachfolgende Bewegungsbefehle kann die Auflösung durch MoveOn() wiederhergestellt werden.

<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](DE-UO-Topic-movement#uo-fixwalk)

[Bewegung](DE-UO-Topic-movement)

Veralteter Befehl zum Reparieren eines anderen nativen Clients. In ClassicUO wird lediglich eine Meldung ausgegeben, dass ein solcher Patch nicht erforderlich ist. Beeinträchtigt weder Bewegung, Sprache noch Behälter.

<a id="api-uo-getdirection"></a>
### [UO.GetDirection](DE-UO-Topic-movement#uo-getdirection)

[Bewegung](DE-UO-Topic-movement)

Gibt die Richtung (0–7) zurück, in die das Mobiltelefon mit ObjID zeigt.

<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](DE-UO-Topic-world-geometry#uo-getnextstepz)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Berechnet die erwartete Z-Ebene für den nächsten Schritt von (CurrX, CurrY) in die Richtung (DestX, DestY) in der Welt WorldNum, beginnend bei CurrZ.

<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](DE-UO-Topic-movement#uo-getwalkmounttimer)

[Bewegung](DE-UO-Topic-movement)

Gibt die aktuelle Gehverzögerung (in Millisekunden) zurück, die verwendet wird, wenn der Charakter bestiegen ist und läuft.

<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](DE-UO-Topic-movement#uo-getwalkunmounttimer)

[Bewegung](DE-UO-Topic-movement)

Gibt die aktuelle Gehverzögerung (in Millisekunden) zurück, die beim Gehen des Charakters verwendet wird.

<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](DE-UO-Topic-movement#uo-laststepquseddoor)

[Bewegung](DE-UO-Topic-movement)

When `moveOpenDoor` is enabled, `StepQ` now probes the actual ClassicUO door in the step direction and updates this state automatically before queuing the step. If no represented door is found, the normal OpenDoor fallback is still attempted but the automatic recognized-door flag remains `0`.

<a id="api-uo-massmove"></a>
### [UO.MassMove](DE-UO-Topic-items#uo-massmove)

[Gegenstände](DE-UO-Topic-items)

Ermöglicht Ihnen, die Bewegung eines Referenzelements mit vielen Objekten desselben Typs zu duplizieren.

<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](DE-UO-Topic-shops-vendors#uo-masspricemove)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Für Shards, bei denen der Preis eines Artikels in dem Moment festgelegt wird, in dem der Artikel in die Tasche des Händlers gelegt wird (z. B. AoP, Wolfpack), können Sie den Befehl MassPriceMove verwenden, um den Preis für eine große Anzahl identischer Artikel festzulegen.

<a id="api-uo-move"></a>
### [UO.Move](DE-UO-Topic-movement#uo-move)

[Bewegung](DE-UO-Topic-movement)

Gibt den aktuellen Bewegungszustand über IsMoving zurück: 1 – der Charakter bewegt sich, 0 – bewegt sich nicht. Akzeptiert keine Koordinaten und startet keine Routensuche. Wenn das Ergebnis ungleich Null ist, wird TicksAnim aktualisiert. Um zu einem Punkt zu gelangen, verwenden Sie MoveXY, NewMoveXY oder MoveXYZ.

<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](DE-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

[Bewegung](DE-UO-Topic-movement)

The getter returns the current flag; the setter stores true/false. The Pathfinder applies it separately from moveThroughCorner when both orthogonal side cells of a diagonal are blocked.

<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](DE-UO-Topic-boats#uo-moveboat)

[Boote](DE-UO-Topic-boats)

Steuert das vom Charakter gesteuerte Boot über die HS-Stapelsteuerung (derselbe Mechanismus wie die Maussteuerung im offiziellen Client; 0xBF-Stapel, 0x33-Unterbefehl).

<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](DE-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

[Bewegung](DE-UO-Topic-movement)

The getter returns the current bool state; the setter normalizes to 0/1. When true, the wrapper and Pathfinder abort on disconnect. When false, out-of-game processing pauses without clearing the route, allowing later continuation after reconnection if the surrounding caller remains active.

<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](DE-UO-Topic-movement-Part-2#uo-moveheuristicmult)

[Bewegung](DE-UO-Topic-movement)

The getter returns the configured non-negative weight; the setter clamps negative input to 0. MoveTo applies max(1,value). Optimized=true uses that weight in the A* remaining-distance cost; Optimized=false forces an effective value of 1 for that request.

<a id="api-uo-moveitem"></a>
### [UO.MoveItem](DE-UO-Topic-items-Part-2#uo-moveitem)

[Gegenstände](DE-UO-Topic-items)

Verschiebt einen Gegenstand in den angegebenen Container oder auf den Boden.

<a id="api-uo-moveitems"></a>
### [UO.MoveItems](DE-UO-Topic-items-Part-2#uo-moveitems)

[Gegenstände](DE-UO-Topic-items)

Verschiebt alle Elemente des angegebenen Typs und der angegebenen Farbe vom Quellcontainer in den Zielcontainer.

<a id="api-uo-moveoff"></a>
### [UO.MoveOff](DE-UO-Topic-movement#uo-moveoff)

[Bewegung](DE-UO-Topic-movement)

Verhindert weitere Bewegungen durch den Skriptmanager. CancelMove ruft den gleichen Pfad auf wie MoveOff. Für nachfolgende Bewegungsbefehle kann die Auflösung durch MoveOn() wiederhergestellt werden.

<a id="api-uo-moveon"></a>
### [UO.MoveOn](DE-UO-Topic-movement#uo-moveon)

[Bewegung](DE-UO-Topic-movement)

Ermöglicht die Bewegung durch den Client-Skript-Manager. Legt keine Route fest und sendet den Charakter nicht an einen Punkt.

<a id="api-uo-moverstop"></a>
### [UO.MoverStop](DE-UO-Topic-movement#uo-moverstop)

[Bewegung](DE-UO-Topic-movement)

Stoppt die Wegfindung/Bewegung des aktuellen Clients durch StopMoving. Setzt kein neues Ziel.

<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](DE-UO-Topic-movement-Part-2#uo-moveturncost)

[Bewegung](DE-UO-Topic-movement)

The getter returns the stored non-negative cost; the setter clamps negative input to 0. Scripted A* adds this cost whenever a candidate route changes direction after the first step, preferring straighter routes as the value grows.

<a id="api-uo-movexy"></a>
### [UO.MoveXY](DE-UO-Topic-movement#uo-movexy)

[Bewegung](DE-UO-Topic-movement)

Verschiebt das Zeichen mit der aktuellen Höhe und Genauigkeitstoleranz auf Xdst, Ydst. Gibt 1 nur zurück, wenn die endgültige Toleranz erreicht ist, andernfalls 0. Optimiert umfasst die Überprüfung der nächsten vier Zellen der Route; Ohne diese Angabe wird der nächstgelegene überprüft. Ein vorberechnetes A* wird bei der Neuplanung verwendet, wenn sich Hindernisse ändern. Die Genauigkeit ist auf die Zellen 0–20 beschränkt, „Running“ wird in einen booleschen Wert konvertiert. Dies ist ein von den manuellen Maus-Crawl-Schiebereglern getrennter Mechanismus.

<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](DE-UO-Topic-movement#uo-movexyz)

[Bewegung](DE-UO-Topic-movement)

Bewegt sich zu einem 3D-Punkt x,y,z. accuracyXY – horizontale Toleranz (0–20), accuracyZ – vertikale Toleranz (0–255), Betrieb – Betriebsmodus. Gibt 1 nur zurück, wenn beide Toleranzen erreicht sind. In erweiterten Formen wird das Timeout in ms angegeben, maxSteps begrenzt die Anzahl der Schritte; 0 bedeutet keine zusätzliche Einschränkung. Die weggelassenen avoidMobiles/openDoors werden von der Laufzeit geerbt.

<a id="api-uo-pmove"></a>
### [UO.PMove](DE-UO-Topic-movement-Part-2#uo-pmove)

[Bewegung](DE-UO-Topic-movement)

Ältere sequentielle Bewegung zu x,y: wählt die Richtung, macht einen Schritt und wartet 75 ms, wiederholt, bis der Punkt erreicht ist, oder 30 Sekunden. Verwendet nicht das volle A*. Die Form mit drei Argumenten akzeptiert z, die aktuelle Implementierung verwendet es jedoch nicht. Um Höhen und Hindernisse zu berücksichtigen, verwenden Sie MoveXYZ.

<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](DE-UO-Topic-movement-Part-2#uo-predicteddirection)

[Bewegung](DE-UO-Topic-movement)

Gibt die vorhergesagte Richtung des Charakters basierend auf dem aktuellen Bewegungspfad zurück.

<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](DE-UO-Topic-character-Part-4#uo-removeearrings)

[Charakter](DE-UO-Topic-character)

Ohrringe entfernen

<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](DE-UO-Topic-client-ui#uo-removefigure)

[Client UI](DE-UO-Topic-client-ui)

Removes the corresponding client-side overlay from `WorldMapGump` and from C# runtime figure state.

<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](DE-UO-Topic-party#uo-removefromparty)

[Gruppe](DE-UO-Topic-party)

Sendet eine Anfrage zum Ausschluss des angegebenen Mobiltelefons aus der Gruppe (Partei).

<a id="api-uo-removehat"></a>
### [UO.RemoveHat](DE-UO-Topic-character-Part-4#uo-removehat)

[Charakter](DE-UO-Topic-character)

Entfernt ein Element aus der Hutebene über Unequip. Das Ergebnis hängt von der Verfügbarkeit des Elements und der Serverberechtigung des Vorgangs ab.

<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](DE-UO-Topic-character-Part-4#uo-removeneckless)

[Charakter](DE-UO-Topic-character)

Entfernen Sie die Halskette

<a id="api-uo-removering"></a>
### [UO.RemoveRing](DE-UO-Topic-character-Part-4#uo-removering)

[Charakter](DE-UO-Topic-character)

Entfernt einen Gegenstand über Unequip aus der Ringebene.

<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](DE-UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Entfernt ein benutzerdefiniertes statisches Objekt anhand seiner ID aus den lokalen Kartendaten.

<a id="api-uo-specmove"></a>
### [UO.Specmove](DE-UO-Topic-combat#uo-specmove)

[Kampf](DE-UO-Topic-combat)

Sendet einen Schritt: Richtung normalisiert durch AND 7, optionales Laufen ermöglicht Laufen. Dabei wird keine Route zu Koordinaten erstellt.

<a id="api-uo-step"></a>
### [UO.Step](DE-UO-Topic-movement-Part-2#uo-step)

[Bewegung](DE-UO-Topic-movement)

Queues the movement request and waits for the ACK/DENY associated with that exact sequence, returning the runtime movement result code.

<a id="api-uo-stepq"></a>
### [UO.StepQ](DE-UO-Topic-movement-Part-2#uo-stepq)

[Bewegung](DE-UO-Topic-movement)

Queues one movement request through PlayerMobile.Walker and returns the real walk sequence/request identifier without waiting for acknowledgement.

<a id="api-uo-stopboat"></a>
### [UO.StopBoat](DE-UO-Topic-boats#uo-stopboat)

[Boote](DE-UO-Topic-boats)

Stoppt das Boot, das der Charakter fährt.
