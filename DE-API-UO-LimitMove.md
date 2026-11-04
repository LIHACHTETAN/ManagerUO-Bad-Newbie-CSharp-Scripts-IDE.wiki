[Українська](API-UO-LimitMove) · [Русский](RU-API-UO-LimitMove) · [English](EN-API-UO-LimitMove) · [Deutsch](DE-API-UO-LimitMove) · [Français](FR-API-UO-LimitMove) · [Italiano](IT-API-UO-LimitMove) · [Español](ES-API-UO-LimitMove) · [繁體中文](ZH-TW-API-UO-LimitMove) · [日本語](JA-API-UO-LimitMove) · [한국어](KO-API-UO-LimitMove)

# UO.LimitMove

```csharp
int UO.LimitMove();
int UO.LimitMove(object? distance);
```

UO.LimitMove() liefert die maximale Entfernung zum Ziel in Feldern. UO.LimitMove(distance) ändert sie und liefert den neuen Wert. Anfangswert: 2000. Null hebt die Entfernungsgrenze auf; negative Werte verursachen einen Fehler und lassen die Einstellung unverändert.

Die Entfernung ist max(abs(targetX-startX), abs(targetY-startY)). Gemeint ist die Zielentfernung, nicht die Länge eines Umwegs. Explizite maxDistance-, maxSteps- und timeout-Argumente gelten weiterhin.

Die Grenze gilt für MoveXY, NewMoveXY, MoveXYZ, PMove, Follow, GetPathArray/GetPathArray3D und Bewegung über die Manager-Karte. Kartendaten werden mit und ohne Spielfenster geladen. Bewegung benötigt eine aktive Spielsitzung; Wände und Kartengrenzen bleiben gültig.

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

## Beispiele

```csharp
int previousLimit = UO.LimitMove();
UO.LimitMove(2000);
UO.Print(UO.LimitMove().ToString());
```

```csharp
UO.LimitMove(0);
int destinationX = 5000;
int destinationY = 1500;
int arrived = UO.NewMoveXY(destinationX, destinationY, true, 1, true);
UO.Print(arrived.ToString());
```

```csharp
int previousLimit = UO.LimitMove();
try
{
    UO.LimitMove(6000);
    var route = UO.GetPathArray(5000, 1500, true, 1);
    UO.Print(route.Length.ToString());
}
finally
{
    UO.LimitMove(previousLimit);
}
```

## Interne Funktionen

`InjectionRuntimeState.LimitMove` → `InjectionApiUO.MoveToCanonical` / `BuildPortablePath` → `ClassicUOInjectionApiBridge.MoveTo` → `Pathfinder.WalkTo`. `NativeFollowController` / `WorldMapController` → `Pathfinder.WalkTo`.

UO.LimitMove begrenzt die Zielentfernung: Standard 2000, Null unbegrenzt. Versteckte Grenzen von 4096 Schritten/Knoten oder 10000 Knoten entfallen. Die Arbeit erfolgt in abbrechbaren Abschnitten. GetPathArray berücksichtigt moveThroughNPC als Ausdauerschwelle sowie moveOpenDoor.


```csharp
int savedLimit = UO.LimitMove();
try
{
    int applied = ApplyLimit(6000);
    UO.Print(applied.ToString());
}
finally { UO.LimitMove(savedLimit); }

int ApplyLimit(int distance)
{
    if (distance < 0) throw new ArgumentOutOfRangeException(nameof(distance));
    return UO.LimitMove(distance);
}
```

```csharp
UO.Print(new MovementLimits(UO).Current().ToString());

class MovementLimits(ClassicUO.CSharp.CSharpGameApi api)
{
    public int Current() => api.LimitMove();
}
```
