[Українська](API-UO-WaitTextEntry) · [Русский](RU-API-UO-WaitTextEntry) · [English](EN-API-UO-WaitTextEntry) · [Deutsch](DE-API-UO-WaitTextEntry) · [Français](FR-API-UO-WaitTextEntry) · [Italiano](IT-API-UO-WaitTextEntry) · [Español](ES-API-UO-WaitTextEntry) · [繁體中文](ZH-TW-API-UO-WaitTextEntry) · [日本語](JA-API-UO-WaitTextEntry) · [한국어](KO-API-UO-WaitTextEntry)

# UO.WaitTextEntry

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.WaitTextEntry(object? arg0);
```

Versucht, Text in den Texteintrag des aktuellen Gumps zu schreiben.

## Parameter

- `Value` – Text bis ToString; als übermittelt gespeichert.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteClientApiCompatibility ruft SetGumpValue(-1, „textentry“, -1, Text(0)) auf. key=-1 ist kein normaler Nullindex: Schreiben ist nur möglich, wenn ein vorhandenes Feld einem solchen ID in der Gump-Implementierung zugeordnet ist.
- Wartet nicht auf einen zukünftigen Gump, öffnet keine Eingabeaufforderung und registriert keinen Hook. Wenn kein passendes Feld vorhanden ist, zeigt SetGumpValue eine Meldung an. Verwenden Sie für ein bekanntes Feld SetGump mit einem expliziten ID/index.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Versucht, Text in den Texteintrag des aktuellen Gumps zu schreiben.

```csharp
UO.WaitTextEntry("Example");
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteClientApiCompatibility ruft SetGumpValue(-1, „textentry“, -1, Text(0)) auf. key=-1 ist kein normaler Nullindex: Schreiben ist nur möglich, wenn ein vorhandenes Feld einem solchen ID in der Gump-Implementierung zugeordnet ist.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitTextEntry("Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Wartet nicht auf einen zukünftigen Gump, öffnet keine Eingabeaufforderung und registriert keinen Hook. Wenn kein passendes Feld vorhanden ist, zeigt SetGumpValue eine Meldung an. Verwenden Sie für ein bekanntes Feld SetGump mit einem expliziten ID/index.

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
        UO.WaitTextEntry("Example");
        UO.Print("Check the target field in the current gump");
        return null;
    }
}
```
