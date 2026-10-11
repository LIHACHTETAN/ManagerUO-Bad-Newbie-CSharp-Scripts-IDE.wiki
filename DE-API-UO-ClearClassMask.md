[Українська](API-UO-ClearClassMask) · [Русский](RU-API-UO-ClearClassMask) · [English](EN-API-UO-ClearClassMask) · [Deutsch](DE-API-UO-ClearClassMask) · [Français](FR-API-UO-ClearClassMask) · [Italiano](IT-API-UO-ClearClassMask) · [Español](ES-API-UO-ClearClassMask) · [繁體中文](ZH-TW-API-UO-ClearClassMask) · [日本語](JA-API-UO-ClearClassMask) · [한국어](KO-API-UO-ClearClassMask)

# UO.ClearClassMask

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.ClearClassMask();
int UO.ClearClassMask(object? arg0);
```

Entfernt eine benutzerdefinierte Geräteregel oder alle Regeln der aktuellen Skriptlaufzeit. Nützlich vor dem Neukonfigurieren von Sätzen oder dem Deaktivieren der temporären Priorität.

## Parameter

- `name` – Optionaler Name, der an SetClassMask übergeben wird. Der Fall ist nicht wichtig. Ohne Argumente werden alle Regeln für diese Laufzeit gelöscht. Dies ist keine Prioritätszeichenfolge: „mage|tank“ ist hier nicht zulässig; Entfernen Sie einzeln oder rufen Sie ohne Argumente auf.

## Rückgabewert

int – Anzahl gelöschter Regeln. Der Name 1 bedeutet gelöscht, 0 – eine solche Regel gab es nicht. Ohne Argumente wird 0..N zurückgegeben, kein boolesches Flag. Vergleichen Sie daher das Gesamtergebnis mit > 0 und nicht mit true.

## Verhalten

- Bricht einen bereits gesendeten Angriff nicht ab und stoppt das Skript nicht. Ändert die Charakterausrüstung nicht.
- Einmal gelöscht, bleibt der Name dem nächsten AttackNearest unbekannt. Entfernen Sie es ebenfalls aus classMask oder registrieren Sie es erneut; Ein unbekannter Name blockiert jede Auswahl.
- Die Laufzeiten und Regeln anderer Personen sind davon nicht betroffen. Für eine reguläre Suche ohne Klassen verwenden Sie classMask=-1 anstelle des leeren obligatorischen Kleidungssatzes.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Entfernen Sie die temporäre Klasse und verwenden Sie die verbleibende Klasse – direktes Skript

**Parameter und Ablauf:**

- Durch das Entfernen wird weder die Waffe gewechselt noch der Kampf beendet. Es verändert lediglich die weitere Klassifizierung.

```csharp
UO.SetClassMask("временный", 0x13B2);
UO.SetClassMask("основной", 0x1415);
UO.ClearClassMask("временный");
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("main_enemy", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Alle Regeln für eine andere Aufgabe neu erstellen – Skriptfunktion

**Parameter und Ablauf:**

- entfernt – Anzahl der entfernten Regeln. Ein neuer Satz wird in derselben Laufzeit erstellt, ohne dass der Client neu gestartet werden muss.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetClassMask("старый_набор", 0x13B2);
    var removed = UO.ClearClassMask();
    UO.SetClassMask("новый_набор", 0x0F50);
    var enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("new_enemy", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Regeln zurücksetzen und zur normalen unmittelbaren Zielszenarioklasse wechseln

**Parameter und Ablauf:**

- Übergeben Sie nicht den Remote-Namen: Das Ergebnis wäre 0. -1 deaktiviert nur Kleidung; Andere Filter funktionieren weiterhin.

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
        UO.SetClassMask("по_одежде", 0x13C4);
        UO.ClearClassMask();
        var classes = -1;
        var enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("enemy_without_classes", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
