[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# Laufzeit API – Bewegungsbefehle

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-addstep"></a>
### [UO.AddStep](DE-UO-Topic-movement#uo-addstep)

[Bewegung](DE-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](DE-UO-Topic-movement#uo-cancelmove)

[Bewegung](DE-UO-Topic-movement)

Deaktiviert die weitere Bewegung durch das Skript über MoveOff.


<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](DE-UO-Topic-movement#uo-fixwalk)

[Bewegung](DE-UO-Topic-movement)

Gibt einen Hinweis aus, dass der ältere native Client-Patch FixWalk von ClassicUO nicht benötigt wird.


<a id="api-uo-getdirection"></a>
### [UO.GetDirection](DE-UO-Topic-movement#uo-getdirection)

[Bewegung](DE-UO-Topic-movement)

Liest die Zeichenrichtung aus dem Clientmodell.


<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](DE-UO-Topic-world-geometry#uo-getnextstepz)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Berechnet die geschätzte Höhe der nächsten Stufe in der angegebenen Richtung.


<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](DE-UO-Topic-movement#uo-getwalkmounttimer)

[Bewegung](DE-UO-Topic-movement)

Zeigt das konfigurierte Intervall eines Schrittes beim Pferderücken in Millisekunden an. Nützlich, um den Modus zu überprüfen, das Timing abzuschätzen und die Einstellung zu speichern, bevor Sie vorübergehend langsamer fahren.


<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](DE-UO-Topic-movement#uo-getwalkunmounttimer)

[Bewegung](DE-UO-Topic-movement)

Zeigt das konfigurierte Intervall eines Gehschritts in Millisekunden an. Nützlich, um den Modus zu überprüfen, das Timing abzuschätzen und die Einstellung zu speichern, bevor Sie vorübergehend langsamer fahren.


<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](DE-UO-Topic-movement#uo-laststepquseddoor)

[Bewegung](DE-UO-Topic-movement)

Liest oder ändert manuell das Flag für den Türöffnungsversuch des letzten StepQ-Befehls.


<a id="api-uo-massmove"></a>
### [UO.MassMove](DE-UO-Topic-items#uo-massmove)

[Gegenstände](DE-UO-Topic-items)

Ermöglicht eine einmalige Massenübertragung von Artikeln des ausgewählten Typs. Ziehen Sie nach dem Aktivieren von MassMove ein passendes Element mit der Maus: Der Quellcontainer wird daraus ermittelt. Weitere Artikel dieser Art aus derselben Quelle folgen automatisch. Der dritte Parameter ist TYPE/Grafik, nicht der ID des Elements. Alle Formulare beinhalten das Warten auf die erste manuelle Übertragung; Das explizite Ziel gibt an, wohin es gehen soll.


<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](DE-UO-Topic-shops-vendors#uo-masspricemove)

[Geschäfte und Händler](DE-UO-Topic-shops-vendors)

Ermöglicht die Massenübertragung von Artikeln eines TYPE mit automatischer Preisauszeichnung im Bestand Ihres Lieferanten. Die Quelle wird durch die erste manuelle Übertragung ermittelt. Jeder Stapel wird vollständig übertragen und gilt als ein Artikel; Nach seiner Preisanfrage antwortet der Kunde und setzt die Warteschlange erst dann fort.


<a id="api-uo-move"></a>
### [UO.Move](DE-UO-Topic-movement#uo-move)

[Bewegung](DE-UO-Topic-movement)

Liest, ob es eine automatische Route oder noch nicht abgeschlossene Zeichenschritte gibt.


<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](DE-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

[Bewegung](DE-UO-Topic-movement)

Diagonale Auflösung mit zwei blockierten Seitenquadraten.


<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](DE-UO-Topic-boats#uo-moveboat)

[Boote](DE-UO-Topic-boats)

Fordert die Richtung und Geschwindigkeit des Bootes an.


<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](DE-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

[Bewegung](DE-UO-Topic-movement)

Stoppen/verweigern Sie die Bewegung, wenn die Verbindung getrennt wird.


<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](DE-UO-Topic-movement-Part-2#uo-moveheuristicmult)

[Bewegung](DE-UO-Topic-movement)

Heuristischer Pathfinder-Multiplikator in Prozent.


<a id="api-uo-moveitem"></a>
### [UO.MoveItem](DE-UO-Topic-items-Part-2#uo-moveitem)

[Gegenstände](DE-UO-Topic-items)

Transportiert einen bestimmten Gegenstand/Stapel durch serial: gefangen und in einen Behälter oder auf den Boden fallen gelassen.


<a id="api-uo-moveitems"></a>
### [UO.MoveItems](DE-UO-Topic-items-Part-2#uo-moveitems)

[Gegenstände](DE-UO-Topic-items)

Überträgt alle geeigneten Gegenstände direkt von einem Behälter in einen anderen oder auf den Boden. Elemente werden mit graphic und hue ausgewählt; Jeder Stapel wird vollständig übertragen. Dabei geht es um das Tragen von Dingen, nicht um das Gehen von Charakteren oder die interaktive Aktivierung von MassMove.


<a id="api-uo-moveoff"></a>
### [UO.MoveOff](DE-UO-Topic-movement#uo-moveoff)

[Bewegung](DE-UO-Topic-movement)

Deaktiviert kompatible PMove-Schlüsselschritte.


<a id="api-uo-moveon"></a>
### [UO.MoveOn](DE-UO-Topic-movement#uo-moveon)

[Bewegung](DE-UO-Topic-movement)

Ermöglicht kompatible PMove-Schlüsselschritte.


<a id="api-uo-moverstop"></a>
### [UO.MoverStop](DE-UO-Topic-movement#uo-moverstop)

[Bewegung](DE-UO-Topic-movement)

Stoppt die automatische Route von Pathfinder.


<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](DE-UO-Topic-movement-Part-2#uo-moveturncost)

[Bewegung](DE-UO-Topic-movement)

Zusätzliche Kosten für Richtungswechsel bei der Wegfindung.


<a id="api-uo-movexy"></a>
### [UO.MoveXY](DE-UO-Topic-movement#uo-movexy)

[Bewegung](DE-UO-Topic-movement)

Verschiebt das Zeichen mit fünf erforderlichen Parametern nach X/Y und wartet auf das Ergebnis.


<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](DE-UO-Topic-movement#uo-movexyz)

[Bewegung](DE-UO-Topic-movement)

Verschiebt den Charakter an einen Punkt in der Welt mit separaten horizontalen und vertikalen Toleranzen.


<a id="api-uo-pmove"></a>
### [UO.PMove](DE-UO-Topic-movement-Part-2#uo-pmove)

[Bewegung](DE-UO-Topic-movement)

Kompatibler Bewegungsbefehl nach X/Y über separate Tastenschritte mit einer Begrenzung von 30 Sekunden.


<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](DE-UO-Topic-movement-Part-2#uo-predicteddirection)

[Bewegung](DE-UO-Topic-movement)

Liest die vorhergesagte Richtungsseite nach den bereits in der Warteschlange befindlichen Schritten des Charakters.


<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](DE-UO-Topic-character-Part-4#uo-removeearrings)

[Charakter](DE-UO-Topic-character)

Fordert die Entfernung eines Elements aus der Ohrschicht an.


<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](DE-UO-Topic-client-ui#uo-removefigure)

[Client UI](DE-UO-Topic-client-ui)

Löscht eine lokale Kartenfigur anhand ihres ID.


<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](DE-UO-Topic-party#uo-removefromparty)

[Gruppe](DE-UO-Topic-party)

Fordert die Entfernung eines Gruppenmitglieds durch serial an.


<a id="api-uo-removehat"></a>
### [UO.RemoveHat](DE-UO-Topic-character-Part-4#uo-removehat)

[Charakter](DE-UO-Topic-character)

Fordert die Entfernung eines Elements aus der Hat-Ebene an.


<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](DE-UO-Topic-character-Part-4#uo-removeneckless)

[Charakter](DE-UO-Topic-character)

Fordert an, dass ein Element aus der Halsebene entfernt wird.


<a id="api-uo-removering"></a>
### [UO.RemoveRing](DE-UO-Topic-character-Part-4#uo-removering)

[Charakter](DE-UO-Topic-character)

Fordert die Entfernung eines Elements aus der Ringebene an.


<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](DE-UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

[Welt & Geometrie](DE-UO-Topic-world-geometry)

Löscht den statischen Benutzerdatensatz unter ID.


<a id="api-uo-specmove"></a>
### [UO.Specmove](DE-UO-Topic-combat#uo-specmove)

[Kampf](DE-UO-Topic-combat)

Sendet eine Schrittanforderung direkt an die Bridge.


<a id="api-uo-step"></a>
### [UO.Step](DE-UO-Topic-movement-Part-2#uo-step)

[Bewegung](DE-UO-Topic-movement)

Fordert einen einzelnen Schritt/eine einzelne Drehung an und wartet, wenn ein Schritt gesendet wurde, auf die Serverbestätigung.


<a id="api-uo-stepq"></a>
### [UO.StepQ](DE-UO-Topic-movement-Part-2#uo-stepq)

[Bewegung](DE-UO-Topic-movement)

Fordert einen Schritt durch die Warteschlange an; Das zusätzliche Formular wartet möglicherweise darauf, dass die Warteschlange frei wird und bestätigt wird.


<a id="api-uo-stopboat"></a>
### [UO.StopBoat](DE-UO-Topic-boats#uo-stopboat)

[Boote](DE-UO-Topic-boats)

Fordert das Boot auf, die Bewegung einzustellen.

[UO.LimitMove](DE-API-UO-LimitMove) — Reichweite der Bewegung. UO.LimitMove begrenzt die Zielentfernung: Standard 2000, Null unbegrenzt. Versteckte Grenzen von 4096 Schritten/Knoten oder 10000 Knoten entfallen. Die Arbeit erfolgt in abbrechbaren Abschnitten. GetPathArray berücksichtigt moveThroughNPC als Ausdauerschwelle sowie moveOpenDoor.
