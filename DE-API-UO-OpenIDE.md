[Українська](API-UO-OpenIDE) · [Русский](RU-API-UO-OpenIDE) · [English](EN-API-UO-OpenIDE) · [Deutsch](DE-API-UO-OpenIDE) · [Français](FR-API-UO-OpenIDE) · [Italiano](IT-API-UO-OpenIDE) · [Español](ES-API-UO-OpenIDE) · [繁體中文](ZH-TW-API-UO-OpenIDE) · [日本語](JA-API-UO-OpenIDE) · [한국어](KO-API-UO-OpenIDE)

# UO.OpenIDE

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.OpenIDE();
void UO.OpenIDE(object? arg0);
```

## Parameter

- `filePath` – Optionaler Pfad. Leerzeichen/Leerzeichen – Öffnen Sie den Editor, ohne eine Datei auszuwählen. relative wird von _manager.AutoloadPath aufgelöst, absolute bleibt erhalten.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge.OpenIDE bereitet den angeforderten Pfad vor, dann ruft Invoke YokoScriptEditorGump.Open(_world,requested) auf. Das Skript aus der Datei wird nicht vom OpenIDE-Befehl ausgeführt.
- Der Editor ist ein grafisches Fenster, keine externe Anwendung Launch. Das Lesen/Anzeigen der Datei hängt von der Existenz des Pfads und der Editorlogik ab.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Öffnet den Grafikeditor C# IDE.

```csharp
UO.OpenIDE();
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.OpenIDE bereitet den angeforderten Pfad vor, dann ruft Invoke YokoScriptEditorGump.Open(_world,requested) auf. Das Skript aus der Datei wird nicht vom OpenIDE-Befehl ausgeführt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.OpenIDE("Example.csx");
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der Editor ist ein grafisches Fenster, keine externe Anwendung Launch. Das Lesen/Anzeigen der Datei hängt von der Existenz des Pfads und der Editorlogik ab.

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
        var path = "C:\\UO Scripts\\Example.csx";
        UO.OpenIDE(path);
        return null;
    }
}
```
