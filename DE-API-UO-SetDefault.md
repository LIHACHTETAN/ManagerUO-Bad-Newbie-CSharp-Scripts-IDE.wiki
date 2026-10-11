[Українська](API-UO-SetDefault) · [Русский](RU-API-UO-SetDefault) · [English](EN-API-UO-SetDefault) · [Deutsch](DE-API-UO-SetDefault) · [Français](FR-API-UO-SetDefault) · [Italiano](IT-API-UO-SetDefault) · [Español](ES-API-UO-SetDefault) · [繁體中文](ZH-TW-API-UO-SetDefault) · [日本語](JA-API-UO-SetDefault) · [한국어](KO-API-UO-SetDefault)

# UO.SetDefault

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetDefault(object? arg0, object? arg1);
```

Speichert den benannten Alias ​​serial im Laufzeitzustand.

## Parameter

- `name` – Benennen Sie den Alias ​​als Text, die Groß- und Kleinschreibung behandelt das Objektwörterbuch.
- `object` – Seriell/Alias ​​über Arg/GetObject. Der Name und serial folgen in dieser Reihenfolge.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteLegacyManualAlias ruft state.Objects.Set(Text(0),Arg(1)) auf. Es gibt keine interaktive Auswahl; die Existenz von serial ist nicht verifiziert.
- Dabei wird der Objektname aufgezeichnet, das Profil wird nicht zurückgesetzt und nicht alle Einstellungen werden auf die Standardwerte zurückgesetzt. Bei nachfolgenden Aufrufen wird der Alias ​​erneut aufgelöst.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Speichert den benannten Alias ​​serial im Laufzeitzustand.

```csharp
UO.SetDefault("manualObject", UO.Self());
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias ruft state.Objects.Set(Text(0),Arg(1)) auf. Es gibt keine interaktive Auswahl; die Existenz von serial ist nicht verifiziert.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetDefault("manualBag", UO.Backpack());
    UO.Print(UO.GetSerial("manualBag"));
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Dabei wird der Objektname aufgezeichnet, das Profil wird nicht zurückgesetzt und nicht alle Einstellungen werden auf die Standardwerte zurückgesetzt. Bei nachfolgenden Aufrufen wird der Alias ​​erneut aufgelöst.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.SetDefault("manualTarget", id);
            UO.Print(UO.GetName("manualTarget"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
