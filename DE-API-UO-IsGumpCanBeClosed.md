[Українська](API-UO-IsGumpCanBeClosed) · [Русский](RU-API-UO-IsGumpCanBeClosed) · [English](EN-API-UO-IsGumpCanBeClosed) · [Deutsch](DE-API-UO-IsGumpCanBeClosed) · [Français](FR-API-UO-IsGumpCanBeClosed) · [Italiano](IT-API-UO-IsGumpCanBeClosed) · [Español](ES-API-UO-IsGumpCanBeClosed) · [繁體中文](ZH-TW-API-UO-IsGumpCanBeClosed) · [日本語](JA-API-UO-IsGumpCanBeClosed) · [한국어](KO-API-UO-IsGumpCanBeClosed)

# UO.IsGumpCanBeClosed

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.IsGumpCanBeClosed(object? arg0);
```

Überprüft, ob das lokale Schließen des Server-Gumps mit der rechten Maustaste zulässig ist.

## Parameter

- `GumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.

## Rückgabewert

int — 1, wenn das Fenster existiert und CanCloseWithRightClick aktiviert ist; andernfalls 0. Dies ist nicht auf das Schließen oder das Vorhandensein einer Schaltfläche „Abbrechen“ zurückzuführen.

## Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- NoClose verbietet CloseSimpleGump; Die Möglichkeit, ButtonID an den Server zu senden, ist eine separate Aktion.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Bedingtes Schließen – direktes Skript

**Parameter und Ablauf:**

- 0 – Fensterindex. Verifizierung und Abschluss sind unterschiedliche Herausforderungen; Der Index kann sich zwischen ihnen ändern.

```csharp
if (Truth(UO.IsGumpCanBeClosed(0)))
{
    UO.CloseSimpleGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Show Close Disable – Skriptfunktion

**Parameter und Ablauf:**

- closable=0 für ein vorhandenes Fenster bedeutet, dass das Fenster nicht geschlossen werden kann, nicht das Fehlen des Fensters.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var closable = UO.IsGumpCanBeClosed(0);
        UO.Print(Convert.ToString(closable));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Ungültiger Index – Skriptklasse

**Parameter und Ablauf:**

- -1 ist für diesen Indexbefehl nicht gültig und ergibt 0; Dies ist nicht die letzte Fensterauswahl.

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
        var result = UO.IsGumpCanBeClosed(-1);
        UO.Print(Convert.ToString(result));
        return null;
    }
}
```
