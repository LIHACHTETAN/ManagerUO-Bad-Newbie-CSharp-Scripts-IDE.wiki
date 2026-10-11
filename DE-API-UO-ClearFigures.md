[Українська](API-UO-ClearFigures) · [Русский](RU-API-UO-ClearFigures) · [English](EN-API-UO-ClearFigures) · [Deutsch](DE-API-UO-ClearFigures) · [Français](FR-API-UO-ClearFigures) · [Italiano](IT-API-UO-ClearFigures) · [Español](ES-API-UO-ClearFigures) · [繁體中文](ZH-TW-API-UO-ClearFigures) · [日本語](JA-API-UO-ClearFigures) · [한국어](KO-API-UO-ClearFigures)

# UO.ClearFigures

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ClearFigures();
```

Löscht alle benutzerdefinierten Kartenformen und ihre Laufzeiteinträge.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Löscht WorldMapGump.ClearYokoMapFigures und Status.MapFigures. Die Basiskarte und UserStatics werden nicht verändert.
- ClearYokoMapFigures löscht die laufende statische Sammlung von WorldMapGump, dann löscht der Befehl MapFigures aus seinem Laufzeitstatus. Dieser Bereinigungsbereich wird durch die gesamte Clientsammlung bestimmt, nicht nur durch den Namen des aufrufenden Skripts.
- Reguläre benutzerdefinierte Kartenbeschriftungen (userMarkers.usr) bleiben erhalten.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Status löschen – direktes Skript

**Parameter und Ablauf:**

- Löscht alle benutzerdefinierten Kartenformen und ihre Laufzeiteinträge.

```csharp
UO.ClearFigures();
```

### 2. Nach dem Setup löschen – Skriptfunktion

**Parameter und Ablauf:**

- Erstellen Sie eine lokale Form für die aktuelle Karte und löschen Sie dann alle benutzerdefinierten Formen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(9) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = figure[2] + 1;
    figure[5] = figure[3] + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    var figureId = UO.AddFigure(figure);
    UO.ClearFigures();
    return null;
}
```

### 3. Re-Purge – Skriptklasse

**Parameter und Ablauf:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```
