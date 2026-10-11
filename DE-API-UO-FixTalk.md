[Українська](API-UO-FixTalk) · [Русский](RU-API-UO-FixTalk) · [English](EN-API-UO-FixTalk) · [Deutsch](DE-API-UO-FixTalk) · [Français](FR-API-UO-FixTalk) · [Italiano](IT-API-UO-FixTalk) · [Español](ES-API-UO-FixTalk) · [繁體中文](ZH-TW-API-UO-FixTalk) · [日本語](JA-API-UO-FixTalk) · [한국어](KO-API-UO-FixTalk)

# UO.FixTalk

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.FixTalk();
```

Gibt einen Hinweis aus, dass der ältere native Client-Patch FixTalk von ClassicUO nicht benötigt wird.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Der Zweig ExecuteLegacyManualAlias ruft nur SystemMessage auf. Bewegung, Sprache, Container oder Netzwerkprotokoll werden nicht korrigiert.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Kompatibilitätshinweis – Direct Script

**Parameter und Ablauf:**

- Die Meldung beschreibt, dass der alte Patch nicht benötigt wird.

```csharp
UO.FixTalk();
```

### 2. Prozedur aufrufen – Skriptfunktion

**Parameter und Ablauf:**

- Das Kompatibilitätsverfahren verändert die Spielwelt nicht.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.FixTalk();
}
```

### 3. Skriptfortsetzung – Skriptklasse

**Parameter und Ablauf:**

- Nach der Diagnosemeldung wird die Ausführung fortgesetzt.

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
        UO.FixTalk();
        UO.Print("continued");
        return null;
    }
}
```
