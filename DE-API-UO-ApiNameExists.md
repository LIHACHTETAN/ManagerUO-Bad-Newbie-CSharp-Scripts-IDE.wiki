[Українська](API-UO-ApiNameExists) · [Русский](RU-API-UO-ApiNameExists) · [English](EN-API-UO-ApiNameExists) · [Deutsch](DE-API-UO-ApiNameExists) · [Français](FR-API-UO-ApiNameExists) · [Italiano](IT-API-UO-ApiNameExists) · [Español](ES-API-UO-ApiNameExists) · [繁體中文](ZH-TW-API-UO-ApiNameExists) · [日本語](JA-API-UO-ApiNameExists) · [한국어](KO-API-UO-ApiNameExists)

# UO.ApiNameExists

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.ApiNameExists(object? arg0);
```

Überprüft die Registrierung des Namens der aufgerufenen nativen Funktion.

## Parameter

- `name` – Obligatorisch string: Der genaue registrierte Name, nicht der aufrufende Ausdruck. Groß- und Kleinschreibung sind nicht wichtig; UO. wird nicht automatisch hinzugefügt. Ein leerer oder unbekannter Name ergibt 0. Benutzerprozeduren werden nicht berücksichtigt.

## Rückgabewert

int 1 wenn eine Registrierung vorliegt, sonst 0. Vergleiche mit true/false oder 1/0 sind akzeptabel. Das Ergebnis bestätigt nicht die Existenz des Spielobjekts, den Erfolg der Aktion oder die Auflösung des Servers.

## Verhalten

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. UO.ApiNameExists – 1 – direktes Skript

**Parameter und Ablauf:**

- Das erste Beispiel testet den Spielnamen mit einem expliziten UO. und gibt 1 zurück. Der genaue Name, der getestet wird, und die Anzahl der erforderlichen Argumente sind im Aufruf sichtbar.

```csharp
return UO.ApiNameExists("UO.GetType");
```

### 2. UO.ApiNameExists — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Das zweite Beispiel testet C# oder einen gespeicherten Argumentselektor. Int(Wert) existiert, Int() nicht; backpack ist ein Selektor. Das Skript gibt entsprechend den angezeigten Aufrufen 1 oder „1:0“ zurück.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = "Convert.ToInt32";
    return UO.ApiNameExists(name);
    return null;
}
```

### 3. UO.ApiNameExists – 3 – Szenarioklasse

**Parameter und Ablauf:**

- Das dritte Beispiel enthält eine vollständige Hilfsfunktion. Es vergleicht die entfernte Kurzform oder nicht unterstützte Arität mit der verfügbaren Form. Die Parameter Name, First, Second und Count bleiben Namen/Zähler unverändert. Das Ergebnis ist 0 für Anrufprüfungen und 0:1 für Wertprüfungen.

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
        return HasBoth("GetType", "UO.GetType");
        return null;
    }

    dynamic HasBoth(dynamic first, dynamic second)
    {
        return UO.ApiNameExists(first) && UO.ApiNameExists(second);
    }
}
```
