[Українська](API-UO-FillNewWindow) · [Русский](RU-API-UO-FillNewWindow) · [English](EN-API-UO-FillNewWindow) · [Deutsch](DE-API-UO-FillNewWindow) · [Français](FR-API-UO-FillNewWindow) · [Italiano](IT-API-UO-FillNewWindow) · [Español](ES-API-UO-FillNewWindow) · [繁體中文](ZH-TW-API-UO-FillNewWindow) · [日本語](JA-API-UO-FillNewWindow) · [한국어](KO-API-UO-FillNewWindow)

# UO.FillNewWindow

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.FillNewWindow(object? arg0);
```

Löscht das Textfenster, fügt eine Zeile hinzu und zeigt sie an.

## Parameter

- `S` – Zeilentext; der Wert wird in string umgewandelt.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Vor TextPrint wird TextClear ausgeführt; zuvor angesammelte Zeilen werden gelöscht.
- TextPrint fügt eine Zeile hinzu und zeigt YokoTextWindowGump selbst an; TextOpen sichert den offenen Zustand. Bei Pufferüberlauf werden die ältesten Zeilen gelöscht. Dies ist ein separates Textfenster, kein Server-Gump und kein UO.GetInfo.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Zeile anzeigen - direktes Skript

**Parameter und Ablauf:**

- Der Text wird an das Client-Textfenster gesendet.

```csharp
UO.FillNewWindow("Status ready");
```

### 2. Text aus Variable – Skriptfunktion

**Parameter und Ablauf:**

- Der String wird aus dem lokalen Strom HP gebildet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillNewWindow(status);
    return null;
}
```

### 3. Zwei aufeinanderfolgende Zeilen – Skriptklasse

**Parameter und Ablauf:**

- Der zweite Befehl ersetzt den Inhalt: Was übrig bleibt, ist Zweiter.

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
        UO.FillNewWindow("first");
        UO.FillNewWindow("second");
        return null;
    }
}
```
