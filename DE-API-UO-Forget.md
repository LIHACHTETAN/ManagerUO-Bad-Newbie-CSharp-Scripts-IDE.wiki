[Українська](API-UO-Forget) · [Русский](RU-API-UO-Forget) · [English](EN-API-UO-Forget) · [Deutsch](DE-API-UO-Forget) · [Français](FR-API-UO-Forget) · [Italiano](IT-API-UO-Forget) · [Español](ES-API-UO-Forget) · [繁體中文](ZH-TW-API-UO-Forget) · [日本語](JA-API-UO-Forget) · [한국어](KO-API-UO-Forget)

# UO.Forget

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Forget(object? arg0);
```

Entfernt ohne Meldung den gespeicherten Namen aus Laufzeitobjekten.

## Parameter

- `name` – Der Eintragsname, der in string konvertiert wird.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Der Zweig ruft state.Objects.Remove auf. Im Gegensatz zu DeleteObject druckt dieses Formular keine Bestätigung aus und meldet auch keinen fehlenden Namen. Das Spielweltobjekt wird nicht gelöscht.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Temporären Namen löschen – direktes Skript

**Parameter und Ablauf:**

- Lediglich die Zuordnung des Namens zu serial wird entfernt.

```csharp
UO.EasyObject("temporary",UO.Self());
UO.Forget("temporary");
```

### 2. Fehlender Name – Skriptfunktion

**Parameter und Ablauf:**

- Ein fehlender Name ist ohne Nachricht zulässig.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Forget("missing-example-name");
    return null;
}
```

### 3. Name aus Variable – Skriptklasse

**Parameter und Ablauf:**

- Die Löschung bezieht sich auf die genaue Namenszeichenfolge.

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
        UO.EasyObject(name, UO.Self());
        UO.Forget(name);
        return null;
    }
}
```
