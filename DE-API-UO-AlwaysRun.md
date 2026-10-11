[Українська](API-UO-AlwaysRun) · [Русский](RU-API-UO-AlwaysRun) · [English](EN-API-UO-AlwaysRun) · [Deutsch](DE-API-UO-AlwaysRun) · [Français](FR-API-UO-AlwaysRun) · [Italiano](IT-API-UO-AlwaysRun) · [Español](ES-API-UO-AlwaysRun) · [繁體中文](ZH-TW-API-UO-AlwaysRun) · [日本語](JA-API-UO-AlwaysRun) · [한국어](KO-API-UO-AlwaysRun)

# UO.AlwaysRun

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? arg0);
```

Liest oder ändert die konstante Laufeinstellung des aktuellen ClassicUO-Profils.

## Parameter

- `enabled` - `0` deaktiviert den Dauerbetrieb; Jeder Wert ungleich Null schaltet es ein.

## Rückgabewert

Das Formular ohne Argumente gibt `1` zurück, wenn die Einstellung aktiviert ist, andernfalls `0`. Die Argumentform gibt `null` zurück.

## Verhalten

- Der Wert wird aus dem aktuellen Profil gelesen. Die Einstellung ändert sich `AlwaysRun` und speichert das aktuelle Profil. Ohne aktives Profil gibt der Getter `0` zurück und der Setter meldet einen Fehler im Client-Protokoll und ändert die Einstellung nicht.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Lesen Sie die Einstellung; 1 bedeutet, dass der Dauerlauf aktiviert ist. - direktes Drehbuch

**Parameter und Ablauf:**

- Lesen Sie die Einstellung; 1 bedeutet, dass der Dauerlauf aktiviert ist.

```csharp
var isAlwaysRunning = UO.AlwaysRun();
UO.Print(Convert.ToString(isAlwaysRunning));
```

### 2. Aktivieren Sie den Dauerbetrieb und speichern Sie die aktuellen Profileinstellungen. - Skriptfunktion

**Parameter und Ablauf:**

- Aktivieren Sie den Dauerbetrieb und speichern Sie die aktuellen Profileinstellungen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AlwaysRun(1);
    return null;
}
```

### 3. Deaktivieren Sie die ständige Ausführung nur, wenn sie derzeit aktiviert ist. - Skriptklasse

**Parameter und Ablauf:**

- Deaktivieren Sie die ständige Ausführung nur, wenn sie derzeit aktiviert ist.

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
        if (Truth(UO.AlwaysRun() != 0))
        {
            UO.AlwaysRun(0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
