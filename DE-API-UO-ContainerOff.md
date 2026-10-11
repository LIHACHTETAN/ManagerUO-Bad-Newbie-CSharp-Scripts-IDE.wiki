[Українська](API-UO-ContainerOff) · [Русский](RU-API-UO-ContainerOff) · [English](EN-API-UO-ContainerOff) · [Deutsch](DE-API-UO-ContainerOff) · [Français](FR-API-UO-ContainerOff) · [Italiano](IT-API-UO-ContainerOff) · [Español](ES-API-UO-ContainerOff) · [繁體中文](ZH-TW-API-UO-ContainerOff) · [日本語](JA-API-UO-ContainerOff) · [한국어](KO-API-UO-ContainerOff)

# UO.ContainerOff

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ContainerOff();
```

Setzt den angegebenen empfangenden Laufzeitcontainer zurück.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Ruft UnsetReceivingContainer auf und schreibt State.ReceivingContainer=0. Die folgenden Grab-Vorgänge ohne explizite Zuweisung verwenden den Rucksack, sofern einer verfügbar ist. Elemente werden nicht verschoben und das Containerfenster wird nicht geschlossen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Zuweisung zurücksetzen – Direktskript

**Parameter und Ablauf:**

- Der Zustand ReceivingContainer wird zu 0.

```csharp
UO.ContainerOff();
```

### 2. Nach Zuweisung zurücksetzen – Script-Funktion

**Parameter und Ablauf:**

- Die Zuweisung wird gelöscht; Durch die Aktion wird der Inhalt nicht verschoben.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetReceivingContainer("backpack");
    UO.ContainerOff();
    return null;
}
```

### 3. Zurücksetzen – Skriptklasse

**Parameter und Ablauf:**

- Der Nullzustand ermöglicht ein wiederholtes Zurücksetzen.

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
        UO.ContainerOff();
        UO.ContainerOff();
        return null;
    }
}
```
