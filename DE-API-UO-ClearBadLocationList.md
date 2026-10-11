[Українська](API-UO-ClearBadLocationList) · [Русский](RU-API-UO-ClearBadLocationList) · [English](EN-API-UO-ClearBadLocationList) · [Deutsch](DE-API-UO-ClearBadLocationList) · [Français](FR-API-UO-ClearBadLocationList) · [Italiano](IT-API-UO-ClearBadLocationList) · [Español](ES-API-UO-ClearBadLocationList) · [繁體中文](ZH-TW-API-UO-ClearBadLocationList) · [日本語](JA-API-UO-ClearBadLocationList) · [한국어](KO-API-UO-ClearBadLocationList)

# UO.ClearBadLocationList

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ClearBadLocationList();
```

Löscht alle von SetBadLocation gespeicherten Paare.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; es ist nicht true/false oder die Anzahl der Schritte.

## Verhalten

- Ändert nicht die Karte, Charaktere oder Hindernisse auf dem Server. Nur die Anwendungslaufzeitliste wird gelöscht.
- Das bereits empfangene Pfadarray und der Snapshot der Verbote der Laufroute werden nicht verändert. Für ein neues Ergebnis wiederholen Sie die Pfadanforderung oder starten die Bewegung erneut. Die Liste SetBadObject wird separat gelöscht.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Übersichtliche Liste – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Parameter.
- Es gibt keinen Rückgabewert.

```csharp
UO.ClearBadLocationList();
```

### 2. Starten Sie eine neue Reihe von Verboten – Skriptfunktion

**Parameter und Ablauf:**

- Zuerst werden die vorherigen Paare gelöscht, dann wird ein neues hinzugefügt.
- Dabei handelt es sich weder um ein physisches Hindernis noch um eine Änderung der Kundenkarte.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

### 3. Berechnung nach Reinigung wiederholen – Szenarioklasse

**Parameter und Ablauf:**

- Das Ziel liegt vier Zellen östlich, Optimiert=true, Genauigkeit=0.
- Ein leeres Array nach dem Löschen kann auf ein allgemeines Hindernis oder eine Suchbeschränkung zurückzuführen sein.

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
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
        if (Truth(ArrayLength(path) == 0))
        {
            UO.Print("No complete path under current constraints");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
