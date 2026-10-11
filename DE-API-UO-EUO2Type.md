[Українська](API-UO-EUO2Type) · [Русский](RU-API-UO-EUO2Type) · [English](EN-API-UO-EUO2Type) · [Deutsch](DE-API-UO-EUO2Type) · [Français](FR-API-UO-EUO2Type) · [Italiano](IT-API-UO-EUO2Type) · [Español](ES-API-UO-EUO2Type) · [繁體中文](ZH-TW-API-UO-EUO2Type) · [日本語](JA-API-UO-EUO2Type) · [한국어](KO-API-UO-EUO2Type)

# UO.EUO2Type

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.EUO2Type(object? arg0);
```

Dekodiert die EasyUO-Literalnotation in Basis 26 mit A=0.

## Parameter

- `EUO` – EasyUO-Zeichenfolge/Wert. Buchstaben werden in Großbuchstaben umgewandelt; Nicht-Buchstabenzeichen werden übersprungen.

## Rückgabewert

int – der resultierende numerische 32-Bit-Wert; Dies ist keine Hex-Zeichenfolge.

## Verhalten

- Berechnet nacheinander Wert=Wert*26+(Buchstabe-A). Der uint-Akkumulator läuft ungeprüft, sodass der Überlauf die 32-Bits umschließt. Der leere String und der String ohne Buchstaben ergeben 0. Sucht nicht nach irgendwelchen Objekten auf der Welt.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Einzelbuchstabenwert – direktes Skript

**Parameter und Ablauf:**

- B kodiert die Zahl 1.

```csharp
var value = UO.EUO2Type("B");
UO.Print(Convert.ToString(value));
```

### 2. Nicht-Buchstabenzeichen – Skriptfunktion

**Parameter und Ablauf:**

- Der Fall ist nicht wichtig; Der Bindestrich und das Ausrufezeichen werden übersprungen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.EUO2Type("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

### 3. Nulleintrag – Skriptklasse

**Parameter und Ablauf:**

- A kodiert Null; Das Ergebnis gibt keinen Hinweis auf das gefundene Objekt.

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
        var value = UO.EUO2Type("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```
