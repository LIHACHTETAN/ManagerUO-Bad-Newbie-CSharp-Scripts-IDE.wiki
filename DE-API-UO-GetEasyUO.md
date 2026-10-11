[Українська](API-UO-GetEasyUO) · [Русский](RU-API-UO-GetEasyUO) · [English](EN-API-UO-GetEasyUO) · [Deutsch](DE-API-UO-GetEasyUO) · [Français](FR-API-UO-GetEasyUO) · [Italiano](IT-API-UO-GetEasyUO) · [Español](ES-API-UO-GetEasyUO) · [繁體中文](ZH-TW-API-UO-GetEasyUO) · [日本語](JA-API-UO-GetEasyUO) · [한국어](KO-API-UO-GetEasyUO)

# UO.GetEasyUO

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
string UO.GetEasyUO(object? arg0);
```

Liest eine Zeichenfolge aus der Windows-Registrierung des Benutzers EasyUO.

## Parameter

- `number` ist der int/Wert, der von NumberConversions.ToInt konvertiert werden soll. Bildet den Dezimalnamen-Registrierungswert.

## Rückgabewert

string – Wert HKCU\Software\EasyUO\<Nummer>; ist er nicht vorhanden, wird der Name *<Nummer> geprüft. Wenn der Schlüssel/Wert fehlt oder außerhalb von Windows liegt, wird eine leere Zeichenfolge zurückgegeben.

## Verhalten

- Durch das Lesen wird weder ein Schlüssel erstellt noch auf die Spielwelt zugegriffen. Die Legacy-Registrierungsschnittstelle unterscheidet sich von GetGlobal. Fehler beim Zugriff auf die Systemregistrierung können sich ausbreiten; Es gibt keinen separaten Haken in der Brücke.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Eintrag 1 lesen – Direktskript

**Parameter und Ablauf:**

- Der Name wird zuerst 1 gelesen, dann *1.

```csharp
var value = UO.GetEasyUO(1);
UO.Print(value);
```

### 2. Auf leeres Ergebnis prüfen – Skriptfunktion

**Parameter und Ablauf:**

- Eine leere Zeichenfolge kann kein Wert oder gespeicherter leerer Text sein.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetEasyUO(999);
    if (Truth(Len(value) == 0))
    {
        UO.Print("empty");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Gespeicherte Nummer - Skriptklasse

**Parameter und Ablauf:**

- Die Zahl definiert den Registrierungswert, nicht den serial des Objekts.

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
        var number = 2;
        var value = UO.GetEasyUO(number);
        UO.Print(value);
        return null;
    }
}
```
