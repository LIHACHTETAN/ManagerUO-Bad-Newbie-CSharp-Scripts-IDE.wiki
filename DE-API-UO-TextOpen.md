[Українська](API-UO-TextOpen) · [Русский](RU-API-UO-TextOpen) · [English](EN-API-UO-TextOpen) · [Deutsch](DE-API-UO-TextOpen) · [Français](FR-API-UO-TextOpen) · [Italiano](IT-API-UO-TextOpen) · [Español](ES-API-UO-TextOpen) · [繁體中文](ZH-TW-API-UO-TextOpen) · [日本語](JA-API-UO-TextOpen) · [한국어](KO-API-UO-TextOpen)

# UO.TextOpen

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.TextOpen();
```

Öffnet ein lokales Textfenster.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Speichert _textWindowOpen=true und ruft YokoTextWindowGump.Show mit dem aktuellen _textWindow auf. Der Puffer wird nicht gelöscht; Beim erneuten Öffnen werden die akkumulierten Zeilen angezeigt.
- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Öffnet ein lokales Textfenster.

```csharp
UO.TextOpen();
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Speichert _textWindowOpen=true und ruft YokoTextWindowGump.Show mit dem aktuellen _textWindow auf. Der Puffer wird nicht gelöscht; Beim erneuten Öffnen werden die akkumulierten Zeilen angezeigt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.TextPrint("Example");
    UO.TextOpen();
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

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
        UO.TextOpen();
        UO.Wait(500);
        UO.TextClose();
        return null;
    }
}
```
