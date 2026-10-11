[Українська](API-UO-Bow) · [Русский](RU-API-UO-Bow) · [English](EN-API-UO-Bow) · [Deutsch](DE-API-UO-Bow) · [Français](FR-API-UO-Bow) · [Italiano](IT-API-UO-Bow) · [Español](ES-API-UO-Bow) · [繁體中文](ZH-TW-API-UO-Bow) · [日本語](JA-API-UO-Bow) · [한국어](KO-API-UO-Bow)

# UO.Bow

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Bow();
```

Sendet die Aktion des Bogencharakters über GameActions.EmoteAction.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Dies ist die Animation/Aktion des Charakters. Der Befehl gibt keine Serverbestätigung zurück und wartet nicht auf den Abschluss der Animation.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Bow – direktes Drehbuch

**Parameter und Ablauf:**

- Schicken Sie eine Verbeugung.

```csharp
UO.Bow();
```

### 2. Verbeugen Sie sich beim Verbinden – Skriptfunktion

**Parameter und Ablauf:**

- Vor dem Absenden der Aktion wird die Verbindung überprüft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.Bow();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Hallo Prozedur – Skriptklasse

**Parameter und Ablauf:**

- Die vollständig deklarierte Prozedur löst dieselbe Aktion aus.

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
        Greet();
        return null;
    }

    void Greet()
    {
        UO.Bow();
    }
}
```
