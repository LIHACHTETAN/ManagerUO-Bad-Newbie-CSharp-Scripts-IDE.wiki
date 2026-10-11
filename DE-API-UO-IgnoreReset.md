[Українська](API-UO-IgnoreReset) · [Русский](RU-API-UO-IgnoreReset) · [English](EN-API-UO-IgnoreReset) · [Deutsch](DE-API-UO-IgnoreReset) · [Français](FR-API-UO-IgnoreReset) · [Italiano](IT-API-UO-IgnoreReset) · [Español](ES-API-UO-IgnoreReset) · [繁體中文](ZH-TW-API-UO-IgnoreReset) · [日本語](JA-API-UO-IgnoreReset) · [한국어](KO-API-UO-IgnoreReset)

# UO.IgnoreReset

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.IgnoreReset();
```

Löscht die normale Liste der ignorierten serial.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge.IgnoreReset ruft State.IgnoredSerials.Clear auf. Entfernt alle serial aus diesem Filter, einschließlich derjenigen, die durch eine andere Suche in der gesamten Bridge-Sitzung hinzugefügt wurden.
- Löscht nicht den Namen AddIgnoreList, löscht keine Objekte und setzt die Ergebnisse von FindType nicht zurück.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Löscht die normale Liste der ignorierten serial.

```csharp
UO.IgnoreReset();
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.IgnoreReset ruft State.IgnoredSerials.Clear auf. Entfernt alle serial aus diesem Filter, einschließlich derjenigen, die durch eine andere Suche in der gesamten Bridge-Sitzung hinzugefügt wurden.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GetIgnoreList());
    UO.IgnoreReset();
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Löscht nicht den Namen AddIgnoreList, löscht keine Objekte und setzt die Ergebnisse von FindType nicht zurück.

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
        UO.Ignore("lasttarget");
        UO.IgnoreReset();
        UO.Print(UO.GetIgnoreList());
        return null;
    }
}
```
