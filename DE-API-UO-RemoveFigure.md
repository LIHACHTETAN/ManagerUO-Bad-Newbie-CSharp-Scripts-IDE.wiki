[Українська](API-UO-RemoveFigure) · [Русский](RU-API-UO-RemoveFigure) · [English](EN-API-UO-RemoveFigure) · [Deutsch](DE-API-UO-RemoveFigure) · [Français](FR-API-UO-RemoveFigure) · [Italiano](IT-API-UO-RemoveFigure) · [Español](ES-API-UO-RemoveFigure) · [繁體中文](ZH-TW-API-UO-RemoveFigure) · [日本語](JA-API-UO-RemoveFigure) · [한국어](KO-API-UO-RemoveFigure)

# UO.RemoveFigure

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.RemoveFigure(object? arg0);
```

Löscht eine lokale Kartenfigur anhand ihres ID.

## Parameter

- `FigureID` - int ID, zurückgegeben AddFigure. Dies ist kein serial-Artikel und kein ID-Gump.

## Rückgabewert

int – das Ergebnis von Bridge.RemoveMapFigure: 1/0 durch das Vorhandensein einer entfernten Figur. Der Laufzeiteintrag wird unabhängig vom Ergebnis der Bridge gelöscht.

## Verhalten

- Ruft zuerst „bridge.RemoveMapFigure“ auf, dann „state.MapFigures.Remove(id)“ und gibt dann das Bridge-Ergebnis zurück. Unbekannt ID erstellt keine Form und löst keine Serveraktion aus.
- Die lokale Figur der Karte ist kein Objekt der Welt. Andere Formen und Servergeometrie ändern sich nicht.
- WorldMapGump speichert Bilder im statischen Wörterbuch des Prozesses. Reguläre Skripte/Chats/Makros einer Welt/eines Profils verwenden ein gemeinsames GetPersistentState und einen Zähler ID; Einzelne Manager-Prozesse teilen keine Zeichnungen. World.Clear/YokoScripts.Clear und der Ladeprofilstatus löschen oder stellen dieses Wörterbuch nicht wieder her (der Loader stellt nur UserStatics wieder her). Daher können Zeichnungen unter Berücksichtigung von worldNum einen Welt-/Profilwechsel im selben Prozess überstehen; Der neue Zustand kann eine bereits vorhandene ID-Zeichnung erneut hervorheben. ClearFigures löscht explizit Zeichnungen und aktuelle Zustandsdatensätze. Erfolg – ​​Daten werden geschrieben/gelöscht, kein Anzeigenachweis.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Löscht eine lokale Kartenfigur anhand ihres ID.

```csharp
UO.Print(UO.RemoveFigure(1));
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Ruft zuerst „bridge.RemoveMapFigure“ auf, dann „state.MapFigures.Remove(id)“ und gibt dann das Bridge-Ergebnis zurück. Unbekannt ID erstellt keine Form und löst keine Serveraktion aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.RemoveFigure(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die lokale Figur der Karte ist kein Objekt der Welt. Andere Formen und Servergeometrie ändern sich nicht.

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
        var id = 1;
        var first = UO.RemoveFigure(id);
        var second = UO.RemoveFigure(id);
        UO.Print(Convert.ToString(first) + " " + Convert.ToString(second));
        return null;
    }
}
```
