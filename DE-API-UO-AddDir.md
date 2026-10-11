[Українська](API-UO-AddDir) · [Русский](RU-API-UO-AddDir) · [English](EN-API-UO-AddDir) · [Deutsch](DE-API-UO-AddDir) · [Français](FR-API-UO-AddDir) · [Italiano](IT-API-UO-AddDir) · [Español](ES-API-UO-AddDir) · [繁體中文](ZH-TW-API-UO-AddDir) · [日本語](JA-API-UO-AddDir) · [한국어](KO-API-UO-AddDir)

# UO.AddDir

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.AddDir(object? arg0);
```

## Parameter

- `directions` ist eine in der Legacy-Liste gespeicherte Zeichenfolge. Die Bedeutung und das Format des Werts hängen vom kompatiblen Skript ab, das ihn verwendet.

## Rückgabewert

`void`. Der hinzugefügte Eintrag ist keine Bestätigung der Bewegung.

## Verhalten

- Der Wert wird zur Liste `AddDir` des aktuellen Laufzeitstatus hinzugefügt. Der Aufruf selbst übergibt kein Bewegungspaket, bewegt das Zeichen nicht und verfügt nicht über einen dokumentierten öffentlichen Getter zum Lesen dieser Liste.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Speichern Sie die Richtung als Legacy-kompatiblen Eintrag, ohne das Zeichen zu verschieben. - direktes Drehbuch

**Parameter und Ablauf:**

- Speichern Sie die Richtung als Legacy-kompatiblen Eintrag, ohne das Zeichen zu verschieben.

```csharp
UO.AddDir("E");
```

### 2. Übergeben Sie den Wert von der Variablen an die Legacy-Liste AddDir. - Skriptfunktion

**Parameter und Ablauf:**

- Übergeben Sie den Wert von der Variablen an die Legacy-Liste AddDir.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var directionEntry = "north-east";
    UO.AddDir(directionEntry);
    return null;
}
```

### 3. Jeder Aufruf fügt dem Laufzeitstatus einen weiteren String-Eintrag hinzu. - Skriptklasse

**Parameter und Ablauf:**

- Jeder Aufruf fügt dem Laufzeitstatus einen weiteren String-Eintrag hinzu.
- Auch die Hilfsprozedur sendet keinen Bewegungsbefehl.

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
        AddLegacyDirection("W");
        return null;
    }

    void AddLegacyDirection(dynamic entry)
    {
        UO.AddDir(entry);
    }
}
```
