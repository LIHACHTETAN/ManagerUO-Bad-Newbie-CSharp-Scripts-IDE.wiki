[Українська](API-UO-ClearUserStatics) · [Русский](RU-API-UO-ClearUserStatics) · [English](EN-API-UO-ClearUserStatics) · [Deutsch](DE-API-UO-ClearUserStatics) · [Français](FR-API-UO-ClearUserStatics) · [Italiano](IT-API-UO-ClearUserStatics) · [Español](ES-API-UO-ClearUserStatics) · [繁體中文](ZH-TW-API-UO-ClearUserStatics) · [日本語](JA-API-UO-ClearUserStatics) · [한국어](KO-API-UO-ClearUserStatics)

# UO.ClearUserStatics

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ClearUserStatics();
```

Entfernt alle statischen Benutzerlaufzeiteinträge und lokalen statischen Managerobjekte.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- State.UserStatics und Managerobjekte werden gelöscht. Hochgeladene Kartendateien und echte Serverelemente werden nicht gelöscht.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Status löschen – direktes Skript

**Parameter und Ablauf:**

- Entfernt alle statischen Benutzerlaufzeiteinträge und lokalen statischen Managerobjekte.

```csharp
UO.ClearUserStatics();
```

### 2. Nach dem Setup löschen – Skriptfunktion

**Parameter und Ablauf:**

- Fügen Sie der aktuellen Zelle eine lokale Statik hinzu und entfernen Sie dann alle benutzerdefinierten Statiken.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var localStatic = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.WorldNum());
    UO.ClearUserStatics();
    return null;
}
```

### 3. Re-Purge – Skriptklasse

**Parameter und Ablauf:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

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
        UO.ClearUserStatics();
        UO.ClearUserStatics();
        return null;
    }
}
```
