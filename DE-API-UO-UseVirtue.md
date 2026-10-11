[Українська](API-UO-UseVirtue) · [Русский](RU-API-UO-UseVirtue) · [English](EN-API-UO-UseVirtue) · [Deutsch](DE-API-UO-UseVirtue) · [Français](FR-API-UO-UseVirtue) · [Italiano](IT-API-UO-UseVirtue) · [Español](ES-API-UO-UseVirtue) · [繁體中文](ZH-TW-API-UO-UseVirtue) · [日本語](JA-API-UO-UseVirtue) · [한국어](KO-API-UO-UseVirtue)

# UO.UseVirtue

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.UseVirtue(object? arg0);
```

Fordert die Anwendung der Tugend.

## Parameter

- `VirtueName` – Name Ehre/Opfer/Tapferkeit/Mitgefühl/Ehrlichkeit/Demut/Gerechtigkeit/Spiritualität ohne Berücksichtigung der Groß-/Kleinschreibung, ohne Leerzeichen, oder double-Text ID 1..8.

## Rückgabewert

Numerisches Flag int: 1 – gültig ID 1..8 gesendet über Send_InvokeVirtueRequest; 0 – unbekannter Name/ungültiger ID. Dies ist keine Bestätigung des Servereffekts.

## Verhalten

- Die Namen entsprechen ID: Ehre=1, Opfer=2, Tapferkeit=3, Mitgefühl=4, Ehrlichkeit=5, Demut=6, Gerechtigkeit=7, Spiritualität=8. Die numerische Analyse dieser Funktion verwendet int.TryParse, keine 0x-Konvertierung.
- Das Team selbst legt kein Folgeziel fest und prüft auch nicht die Tugendpunkte/Verfügbarkeit; Dies wird vom Server bestimmt.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert die Anwendung der Tugend.

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Die Namen entsprechen ID: Ehre=1, Opfer=2, Tapferkeit=3, Mitgefühl=4, Ehrlichkeit=5, Demut=6, Gerechtigkeit=7, Spiritualität=8. Die numerische Analyse dieser Funktion verwendet int.TryParse, keine 0x-Konvertierung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.UseVirtue("1"));
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Das Team selbst legt kein Folgeziel fest und prüft auch nicht die Tugendpunkte/Verfügbarkeit; Dies wird vom Server bestimmt.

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
        var accepted = UO.UseVirtue("Honor");
        if (Truth(accepted))
        {
            UO.Print("Virtue request sent");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
