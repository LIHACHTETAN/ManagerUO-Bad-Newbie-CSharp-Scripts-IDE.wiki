[Українська](API-UO-BandageSelf) · [Русский](RU-API-UO-BandageSelf) · [English](EN-API-UO-BandageSelf) · [Deutsch](DE-API-UO-BandageSelf) · [Français](FR-API-UO-BandageSelf) · [Italiano](IT-API-UO-BandageSelf) · [Español](ES-API-UO-BandageSelf) · [繁體中文](ZH-TW-API-UO-BandageSelf) · [日本語](JA-API-UO-BandageSelf) · [한국어](KO-API-UO-BandageSelf)

# UO.BandageSelf

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.BandageSelf();
```

Platziert den Charakter als UO.Wait-Ziel und verwendet einen aus dem Rucksack ausgewählten Verband vom Typ `0x0E21`. Der Vorgang wird vom Client gesendet und vom Server asynchron ausgeführt.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

`void`. Die Methode gibt den Behandlungsstatus nicht zurück und wartet nicht, bis der Verband abgeschlossen ist.

## Verhalten

- Die Laufzeit legt das Ziel `Self` fest, durchsucht dann den Rucksack nach dem am besten passenden Element des Typs `0x0E21` mit einem beliebigen hue und verwendet es. Wird der Verband nicht gefunden, meldet die Suche dies an das Systemprotokoll; Das Suchergebnis wird nicht an das aufrufende Skript zurückgegeben. Die Möglichkeit und das Ergebnis der Behandlung hängen vom Serverstatus des Charakters ab.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Benutzen Sie einmal den Verband aus dem Rucksack für sich selbst. - direktes Drehbuch

**Parameter und Ablauf:**

- Benutzen Sie einmal den Verband aus dem Rucksack für sich selbst.

```csharp
UO.BandageSelf();
```

### 2. Überprüfen Sie zunächst die Verbindung und lösen Sie dann die Aktion aus. Der Anruf wartet nicht auf das Ende der Behandlung. - Skriptfunktion

**Parameter und Ablauf:**

- Überprüfen Sie zunächst die Verbindung und lösen Sie dann die Aktion aus. Der Anruf wartet nicht auf das Ende der Behandlung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.BandageSelf();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Das Verfahren meldet nur die Verwendung des Verbandes und nicht den Erfolg der Behandlung. - Skriptklasse

**Parameter und Ablauf:**

- Das Verfahren meldet nur die Verwendung des Verbandes und nicht den Erfolg der Behandlung.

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
        ApplyBandage();
        return null;
    }

    void ApplyBandage()
    {
        UO.BandageSelf();
    }
}
```
