[Українська](API-UO-ClearBadObjectList) · [Русский](RU-API-UO-ClearBadObjectList) · [English](EN-API-UO-ClearBadObjectList) · [Deutsch](DE-API-UO-ClearBadObjectList) · [Français](FR-API-UO-ClearBadObjectList) · [Italiano](IT-API-UO-ClearBadObjectList) · [Español](ES-API-UO-ClearBadObjectList) · [繁體中文](ZH-TW-API-UO-ClearBadObjectList) · [日本語](JA-API-UO-ClearBadObjectList) · [한국어](KO-API-UO-ClearBadObjectList)

# UO.ClearBadObjectList

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ClearBadObjectList();
```

Entfernt alle type/hue/Radiusregeln, die von SetBadObject in der aktuellen Laufzeit hinzugefügt wurden.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; es ist nicht true/false oder die Anzahl der Schritte.

## Verhalten

- Es gibt keine Parameter. Ein erneuter Anruf, wenn die Liste leer ist, ist sicher.
- Reinigt SetBadLocation nicht und entfernt keine natürlichen Hindernisse. Eine neue Bewegungs- oder Pfadanforderung verwendet die gelöschte Liste; Die zuvor gestartete Route speichert einen eigenen Snapshot.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Elementregeln zurücksetzen – Direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente; Der Anruf wird auf einer separaten Leitung aufgezeichnet.
- Es gibt kein Ergebnis true/false und es gibt keine Anzahl gelöschter Regeln.

```csharp
UO.ClearBadObjectList();
```

### 2. Regelsatz ersetzen – Skriptfunktion

**Parameter und Ablauf:**

- Nach dem Löschen wird nur type=0x398C einer beliebigen Farbe hinzugefügt.
- Radius=2 schließt ein 5×5-Quadrat um geeignete Elemente in der nächsten Route aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

### 3. Pfad nach vollständigem Zurücksetzen der Anwendungsverbote neu berechnen - Skriptklasse

**Parameter und Ablauf:**

- Die beiden Listen sind unabhängig: Beide Befehle werden aufgerufen, um beide zurückzusetzen.
- Die drei Quadrate im Osten sind ein Beispiel für ein Ziel. Passierbarkeit der Karte, Höhe und Suchlimit bleiben erhalten; Ein leeres Array ist immer noch ein gültiges Ergebnis.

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
