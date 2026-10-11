[Українська](API-UO-Snap) · [Русский](RU-API-UO-Snap) · [English](EN-API-UO-Snap) · [Deutsch](DE-API-UO-Snap) · [Français](FR-API-UO-Snap) · [Italiano](IT-API-UO-Snap) · [Español](ES-API-UO-Snap) · [繁體中文](ZH-TW-API-UO-Snap) · [日本語](JA-API-UO-Snap) · [한국어](KO-API-UO-Snap)

# UO.Snap

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.Snap();
int UO.Snap(object? arg0);
int UO.Snap(object? arg0, object? arg1);
int UO.Snap(object? arg0, object? arg1, object? arg2);
```

Speichert einen Schnappschuss des Grafikfensters des Clients.

## Parameter

- `name` – Optionaler Dateiname. .jpg/.jpeg wählt JPEG aus, andere/keine wählt PNG aus. Verzeichnisse aus dem Namen werden entfernt; Es wird nur der Basisname verwendet.
- `file` – Optionaler Dateiname. .jpg/.jpeg wählt JPEG aus, andere/keine wählt PNG aus. Verzeichnisse aus dem Namen werden entfernt; Es wird nur der Basisname verwendet.
- `quality` – Optionaler int, standardmäßig 100, begrenzt auf 1..100. Betrifft JPEG; PNG verwendet keine verlustbehaftete Qualität.
- `includeUI` – Optional bool, Standard true. false zeichnet die Welt/Beleuchtung ohne UI.

## Rückgabewert

Numerisches Flag int: 1 – Bilddatei gespeichert, 0 – Aufnahme-/Schreibfehler. Ohne Grafikfenster löst RequireGameView vor TakeScreenshot einen Fehler aus.

## Verhalten

- TakeScreenshot schreibt in ExecutablePath/Data/Client/Screenshots, löscht ungültige Namenszeichen, wählt den Namen automatisch nach Datum aus, wenn er leer ist, fügt _2/_3 hinzu, wenn eine Datei vorhanden ist. Ein beliebiger absoluter Pfad wird nicht verwendet.
- Mit UI liest Backbuffer; ohne UI erstellt RenderTarget2D und rendert die Welt. JPEG setzt FNA_GRAPHICS_JPEG_SAVE_QUALITY vorübergehend mit Wiederherstellung; PNG SaveAsPng. Fehler innerhalb von TakeScreenshot werden protokolliert und als 0 angegeben.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Speichert einen Schnappschuss des Grafikfensters des Clients.

```csharp
UO.Print(UO.Snap());
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- TakeScreenshot schreibt in ExecutablePath/Data/Client/Screenshots, löscht ungültige Namenszeichen, wählt den Namen automatisch nach Datum aus, wenn er leer ist, fügt _2/_3 hinzu, wenn eine Datei vorhanden ist. Ein beliebiger absoluter Pfad wird nicht verwendet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Snap("manual-example.jpg", 85));
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Mit UI liest Backbuffer; ohne UI erstellt RenderTarget2D und rendert die Welt. JPEG setzt FNA_GRAPHICS_JPEG_SAVE_QUALITY vorübergehend mit Wiederherstellung; PNG SaveAsPng. Fehler innerhalb von TakeScreenshot werden protokolliert und als 0 angegeben.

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
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```
