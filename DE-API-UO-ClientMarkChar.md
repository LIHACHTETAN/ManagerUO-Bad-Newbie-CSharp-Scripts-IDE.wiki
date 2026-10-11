[Українська](API-UO-ClientMarkChar) · [Русский](RU-API-UO-ClientMarkChar) · [English](EN-API-UO-ClientMarkChar) · [Deutsch](DE-API-UO-ClientMarkChar) · [Français](FR-API-UO-ClientMarkChar) · [Italiano](IT-API-UO-ClientMarkChar) · [Español](ES-API-UO-ClientMarkChar) · [繁體中文](ZH-TW-API-UO-ClientMarkChar) · [日本語](JA-API-UO-ClientMarkChar) · [한국어](KO-API-UO-ClientMarkChar)

# UO.ClientMarkChar

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ClientMarkChar(object? arg0, object? arg1);
```

Aktualisiert die Client-Beschriftungen LastTarget und/oder LastAttack.

## Parameter

- `actionIndex` - int: 1 - LastTarget; 2 - LastAttack; 3 – beides. Andere Werte geben einen Fehler aus.
- `id` – Seriennummer des Objekts oder unterstützter Name von self/backpack/lasttarget/saved object; Numerische Zeichenfolgen und 0x-Zeichenfolgen werden zur Laufzeit aufgelöst.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- ClientMarkChar modifiziert gespeicherte Ziele, ohne einen Angriff zu senden oder auf das Serverziel zu reagieren. Nachfolgende Befehle können die neue Bezeichnung verwenden.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Update LastTarget – direktes Skript

**Parameter und Ablauf:**

- Das gespeicherte Ziel wird zu Ihrem eigenen Charakter.

```csharp
UO.ClientMarkChar(1,"self");
```

### 2. Aktualisieren Sie beide Beschriftungen – Skriptfunktion

**Parameter und Ablauf:**

- Letzteres Ziel wird für beide Client-Tags verwendet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClientMarkChar(3, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Falsche Aktion – Skriptklasse

**Parameter und Ablauf:**

- Null ist nicht Teil des Aktionssatzes und führt zu einer Fehlermeldung.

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
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```
