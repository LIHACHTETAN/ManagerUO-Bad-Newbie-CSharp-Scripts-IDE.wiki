[Українська](API-UO-DeleteObject) · [Русский](RU-API-UO-DeleteObject) · [English](EN-API-UO-DeleteObject) · [Deutsch](DE-API-UO-DeleteObject) · [Français](FR-API-UO-DeleteObject) · [Italiano](IT-API-UO-DeleteObject) · [Español](ES-API-UO-DeleteObject) · [繁體中文](ZH-TW-API-UO-DeleteObject) · [日本語](JA-API-UO-DeleteObject) · [한국어](KO-API-UO-DeleteObject)

# UO.DeleteObject

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.DeleteObject(object? arg0);
```

Entfernt den gespeicherten Objektnamen aus der Laufzeittabelle.

## Parameter

- `name` – string Name in der Objekttabelle; Nur dieser Eintrag wird gelöscht.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Wenn ein Name gefunden wird, wird der Eintrag gelöscht und eine Bestätigung gedruckt. Wenn kein Name vorhanden ist, wird die Meldung „nicht gefunden“ ausgegeben. Das Serverobjekt und sein Inhalt werden nicht gelöscht.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Erstellten Namen löschen – direktes Skript

**Parameter und Ablauf:**

- Es wird nur die temporäre Verbindung mit dem serial des Charakters entfernt.

```csharp
UO.AddObject("temporary",UO.Self());
UO.DeleteObject("temporary");
```

### 2. Fehlender Name – Skriptfunktion

**Parameter und Ablauf:**

- Ein fehlender Name führt zu einer Diagnosemeldung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DeleteObject("missing-example-name");
    return null;
}
```

### 3. Namen in Variable speichern – Skriptklasse

**Parameter und Ablauf:**

- Die string-Variable gibt den genauen Eintrag an, der gelöscht werden soll.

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
        var name = "temporary";
        UO.AddObject(name, UO.Self());
        UO.DeleteObject(name);
        return null;
    }
}
```
