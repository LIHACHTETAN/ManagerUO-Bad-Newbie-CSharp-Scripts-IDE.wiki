[Українська](Runtime-API-19-Movement-Settings) · [Русский](RU-Runtime-API-19-Movement-Settings) · [English](EN-Runtime-API-19-Movement-Settings) · [Deutsch](DE-Runtime-API-19-Movement-Settings) · [Français](FR-Runtime-API-19-Movement-Settings) · [Italiano](IT-Runtime-API-19-Movement-Settings) · [Español](ES-Runtime-API-19-Movement-Settings) · [繁體中文](ZH-TW-Runtime-API-19-Movement-Settings) · [日本語](JA-Runtime-API-19-Movement-Settings) · [한국어](KO-Runtime-API-19-Movement-Settings)

# Laufzeit API – Bewegungseinstellungen

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.



<!-- PATHFINDING-INITIAL-SETTINGS -->
### Anfangswerte der Wegsuche

In einem neuen Skriptkontext beträgt `UO.moveHeuristicMult()` `120` und `UO.moveTurnCost()` `14`. Ein vom Skript gesetzter Wert bleibt für seine folgenden Bewegungsbefehle erhalten. Der Faktor `100` verwendet die übliche Entfernungsschätzung mit Diagonalen; ein höherer Faktor beschleunigt meist die Suche, garantiert aber nicht den kürzesten Weg. Ein kleinerer Wert kann die Berechnungszeit stark erhöhen. Drehkosten `0` deaktivieren die zusätzliche Strafe für Richtungswechsel. Diese Einstellungen betreffen die Wegsuche, nicht die Bewegungsgeschwindigkeit oder die Grenze von `UO.LimitMove`.

```csharp
int previousHeuristic = (int)UO.moveHeuristicMult();
int previousTurnCost = (int)UO.moveTurnCost();
try
{
    UO.moveHeuristicMult(120);
    UO.moveTurnCost(14);
    UO.Print($"Heuristic: {UO.moveHeuristicMult()}, turn cost: {UO.moveTurnCost()}");
}
finally
{
    UO.moveHeuristicMult(previousHeuristic);
    UO.moveTurnCost(previousTurnCost);
}
```
<!-- /PATHFINDING-INITIAL-SETTINGS -->

<a id="api-uo-movecheckstamina"></a>
### [UO.moveCheckStamina](DE-UO-Topic-movement-Part-2#uo-movecheckstamina)

[Bewegung](DE-UO-Topic-movement)

Mindestausdauer für Bewegungsbefehle.


<a id="api-uo-moveopendoor"></a>
### [UO.moveOpenDoor](DE-UO-Topic-movement-Part-2#uo-moveopendoor)

[Bewegung](DE-UO-Topic-movement)

Versuche, Türen in Fahrtrichtung zu öffnen.


<a id="api-uo-movethroughcorner"></a>
### [UO.moveThroughCorner](DE-UO-Topic-movement-Part-2#uo-movethroughcorner)

[Bewegung](DE-UO-Topic-movement)

Auflösung der Diagonale zwischen Zellen, wobei eine Seitenzelle blockiert ist.


<a id="api-uo-movethroughnpc"></a>
### [UO.moveThroughNPC](DE-UO-Topic-movement-Part-2#uo-movethroughnpc)

[Bewegung](DE-UO-Topic-movement)

Versuche zulassen, Zeichen durchzugehen.


<a id="api-uo-setwalkmounttimer"></a>
### [UO.SetWalkMountTimer](DE-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

[Bewegung](DE-UO-Topic-movement)

Legt das Schrittintervall für das Gehen zu Pferd fest. Verwenden Sie diese Funktion, um absichtlich zu verlangsamen oder zur Standardgeschwindigkeit zurückzukehren. Mit diesem Befehl können Sie Bewegungen nicht über das Standardtempo hinaus beschleunigen.


<a id="api-uo-setwalkunmounttimer"></a>
### [UO.SetWalkUnmountTimer](DE-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

[Bewegung](DE-UO-Topic-movement)

Legt das Gehschrittintervall fest. Verwenden Sie diese Funktion, um absichtlich zu verlangsamen oder zur Standardgeschwindigkeit zurückzukehren. Mit diesem Befehl können Sie Bewegungen nicht über das Standardtempo hinaus beschleunigen.
<!-- EXECUTION-OWNERSHIP -->

## Ausführungszustand und Spieleinstellungen

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Das grafische Kontrollkästchen C# IDE steuert den Editor und nicht die Engine-Ausführung. Die ausdrückliche Modulfreigabe einer Manager-Sitzung ist davon getrennt.

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)
