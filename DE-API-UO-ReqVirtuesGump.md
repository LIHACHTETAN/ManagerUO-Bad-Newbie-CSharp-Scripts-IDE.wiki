[Українська](API-UO-ReqVirtuesGump) · [Русский](RU-API-UO-ReqVirtuesGump) · [English](EN-API-UO-ReqVirtuesGump) · [Deutsch](DE-API-UO-ReqVirtuesGump) · [Français](FR-API-UO-ReqVirtuesGump) · [Italiano](IT-API-UO-ReqVirtuesGump) · [Español](ES-API-UO-ReqVirtuesGump) · [繁體中文](ZH-TW-API-UO-ReqVirtuesGump) · [日本語](JA-API-UO-ReqVirtuesGump) · [한국어](KO-API-UO-ReqVirtuesGump)

# UO.ReqVirtuesGump

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ReqVirtuesGump();
```

Fordert das Tugendfenster eines Charakters an.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- RequestVirtuesGump, wenn es einen Spieler gibt, ruft ReplyGump mit gumpID=0x1CD, Button=1 und serial Zeichen auf. Ohne Player gibt es keine Anfrage.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert das Tugendfenster eines Charakters an.

```csharp
UO.ReqVirtuesGump();
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- RequestVirtuesGump, wenn es einen Spieler gibt, ruft ReplyGump mit gumpID=0x1CD, Button=1 und serial Zeichen auf. Ohne Player gibt es keine Anfrage.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Self() != 0))
    {
        UO.ReqVirtuesGump();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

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
        UO.ReqVirtuesGump();
        UO.Wait(500);
        UO.Print(UO.GetGumpsCount());
        return null;
    }
}
```
