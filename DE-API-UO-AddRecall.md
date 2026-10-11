[Українська](API-UO-AddRecall) · [Русский](RU-API-UO-AddRecall) · [English](EN-API-UO-AddRecall) · [Deutsch](DE-API-UO-AddRecall) · [Français](FR-API-UO-AddRecall) · [Italiano](IT-API-UO-AddRecall) · [Español](ES-API-UO-AddRecall) · [繁體中文](ZH-TW-API-UO-AddRecall) · [日本語](JA-API-UO-AddRecall) · [한국어](KO-API-UO-AddRecall)

# UO.AddRecall

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.AddRecall(object? arg0);
```

## Parameter

- `bookSerial` ist ein Bezeichnerwert, den das kompatible Skript als Legacy-Listeneintrag speichert. Die Laufzeit serialisiert den übergebenen Wert in einen String.

## Rückgabewert

`void`. Der Anruf gibt kein Ergebnis zurück und bestätigt nicht das Vorhandensein des Buches.

## Verhalten

- Der Wert wird zur Liste `AddRecall` des aktuellen Laufzeitstatus hinzugefügt. In ClassicUO sendet diese Kompatibilitätsliste selbst keine Spielbefehle und verfügt nicht über einen dokumentierten öffentlichen Getter zum Lesen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Speichern Sie den Wert als Kompatibilitätsdaten, führen Sie Recall nicht aus. - direktes Drehbuch

**Parameter und Ablauf:**

- Speichern Sie den Wert als Kompatibilitätsdaten, führen Sie Recall nicht aus.

```csharp
UO.AddRecall("0x40012345");
```

### 2. Übergeben Sie den Bezeichner über eine String-Variable. - Skriptfunktion

**Parameter und Ablauf:**

- Übergeben Sie den Bezeichner über eine String-Variable.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddRecall(bookSerial);
    return null;
}
```

### 3. Jeder Aufruf fügt einen separaten Eintrag zu AddRecall der aktuellen Laufzeit hinzu. - Skriptklasse

**Parameter und Ablauf:**

- Jeder Aufruf fügt einen separaten Eintrag zu AddRecall der aktuellen Laufzeit hinzu.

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
        UO.AddRecall("0x40012345");
        UO.AddRecall("0x40012346");
        return null;
    }
}
```
