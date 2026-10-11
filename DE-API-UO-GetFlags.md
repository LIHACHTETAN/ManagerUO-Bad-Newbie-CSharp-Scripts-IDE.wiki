[Українська](API-UO-GetFlags) · [Русский](RU-API-UO-GetFlags) · [English](EN-API-UO-GetFlags) · [Deutsch](DE-API-UO-GetFlags) · [Français](FR-API-UO-GetFlags) · [Italiano](IT-API-UO-GetFlags) · [Español](ES-API-UO-GetFlags) · [繁體中文](ZH-TW-API-UO-GetFlags) · [日本語](JA-API-UO-GetFlags) · [한국어](KO-API-UO-GetFlags)

# UO.GetFlags

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.GetFlags(object? arg0);
```

Liest die Entity.Flags-Bitmaske aus einem lokal bekannten Objekt.

## Parameter

- `id` – Seriennummer des Objekts oder unterstützter Name von self/backpack/lasttarget/saved object; Numerische Zeichenfolgen und 0x-Zeichenfolgen werden zur Laufzeit aufgelöst.

## Rückgabewert

int – ursprüngliche Entity.Flags. Unbekannte/fehlende Entität gibt 0 zurück; es ist eine Maske, kein logisches Ergebnis.

## Verhalten

- GetObject löst den Link auf, dann liest bridge.World.Get Entity.Flags im Spielstream. Ein Nullwert könnte ein Objekt ohne Flags oder ohne Modell bedeuten; Exists trennt diese Fälle. Der Befehl fordert keine Statusaktualisierung an.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Markiert dich selbst – direktes Skript

**Parameter und Ablauf:**

- Die Maske des aktuellen Zeichens wird angezeigt.

```csharp
var flags = UO.GetFlags("self");
UO.Print(Convert.ToString(flags));
```

### 2. Bekannte Zielflags – Skriptfunktion

**Parameter und Ablauf:**

- Die Exists-Prüfung erkennt ein fehlendes Modell.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    if (Truth(UO.Exists(id)))
    {
        var flags = UO.GetFlags(id);
        UO.Print(Convert.ToString(flags));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fehlende serial – Skriptklasse

**Parameter und Ablauf:**

- Ein Nullwert serial stimmt normalerweise nicht mit einer Entität überein und gibt 0 zurück.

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
        var flags = UO.GetFlags(0);
        UO.Print(Convert.ToString(flags));
        return null;
    }
}
```
