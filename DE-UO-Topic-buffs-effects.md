[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# Buffs und Effekte

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Bedienfeld für Effekte und Statusprüfung. Eine negative Statusprüfung bedeutet nicht, dass alle möglichen Auswirkungen fehlen.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](DE-UO-Topic-buffs-effects#uogetbuffbarinfo-1) |
| Poison | [UO.Poisoned](DE-UO-Topic-character-Part-4#uopoisoned) |
| Paralyze | [UO.Paralyzed](DE-UO-Topic-character-Part-4#uoparalyzed) |
| Frozen | [UO.Frozen](DE-UO-Topic-character#uofrozen) |
| Flying | [UO.Flying](DE-UO-Topic-character#uoflying) |
| Widerstand | [UO.GetResist](DE-UO-Topic-character-Part-2#uogetresist) · [UO.GetPhysicalResist](DE-UO-Topic-character-Part-2#uogetphysicalresist) · [UO.GetFireResist](DE-UO-Topic-character-Part-2#uogetfireresist) · [UO.GetColdResist](DE-UO-Topic-character#uogetcoldresist) · [UO.GetPoisonResist](DE-UO-Topic-character-Part-2#uogetpoisonresist) · [UO.GetEnergyResist](DE-UO-Topic-character#uogetenergyresist) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Buff-Bar

[UO.GetBuffBarInfo](DE-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.GetBuffBarInfo

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-character-Part-4#uoparalyzed)

```csharp
var state = UO.Paralyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Vollständige Befehlsreferenz

---

<a name="uo-getbuffbarinfo"></a>
## UO.GetBuffBarInfo

[Українська](UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Русский](RU-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [English](EN-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Deutsch](DE-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Français](FR-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Italiano](IT-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Español](ES-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [繁體中文](ZH-TW-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [日本語](JA-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [한국어](KO-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

<a name="uo-getbuffbarinfo-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetBuffBarInfo();
```

Gibt einen Schnappschuss der Buff-Symbole des aktuellen Charakters zurück.

<a name="uo-getbuffbarinfo-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-getbuffbarinfo-rückgabewert"></a>
### Rückgabewert

Array von Zeilen im Format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 für Timer=uint.MaxValue; sonst max(0,Timer-Time.Ticks). Keine Zeichen/Symbole – leeres Array.

<a name="uo-getbuffbarinfo-verhalten"></a>
### Verhalten

- Die Daten werden von Player.BuffIcons.Values ​​übernommen, ohne dass eine Anfrage an den Server gestellt wird. Der Wert remainingMilliseconds bezieht sich auf den Client-Timer und ist möglicherweise veraltet; -1 bezeichnet einen unbegrenzten Timer, keinen Fehler. Text kann | enthalten Es wird also nicht erwartet, dass es genau vier einfache Wörter enthält.

<a name="uo-getbuffbarinfo-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getbuffbarinfo-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetBuffBarInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getbuffbarinfo-1-zeigen-sie-einen-schnappschuss-der-buff-leiste-an--direktes-skript"></a>
#### 1. Zeigen Sie einen Schnappschuss der Buff-Leiste an – direktes Skript

**Parameter und Ablauf:**

- Jede Zeile enthält type, graphic, Timer-Rest und Text.

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getbuffbarinfo-2-anzahl-bekannter-buffs--skriptfunktion"></a>
#### 2. Anzahl bekannter Buffs – Skriptfunktion

**Parameter und Ablauf:**

- Die Größe spiegelt die aktuellen Client-Symbole wider.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var buffs = UO.GetBuffBarInfo();
    UO.Print(Convert.ToString(ArrayLength(buffs)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getbuffbarinfo-3-frischer-schuss-nach-einer-pause--drehbuchunterricht"></a>
#### 3. Frischer Schuss nach einer Pause – Drehbuchunterricht

**Parameter und Ablauf:**

- Der neue Aufruf liest den aktuellen Satz erneut; Das alte Array bleibt eine Momentaufnahme.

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
        var before = UO.GetBuffBarInfo();
        await Delay(1000);
        var after = UO.GetBuffBarInfo();
        UO.Print(Convert.ToString(ArrayLength(before)) + " " + Convert.ToString(ArrayLength(after)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getbuffbarinfo-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getbuffbarinfo-uogetbuffbarinfo--uogetbuffbarinfo"></a>
#### `UO.GetBuffBarInfo()` — `UO.GetBuffBarInfo()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-02a5ab52bd6b37e4).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](DE-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetBuffBarInfo())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`](DE-Runtime-Helpers-3#helper-37c73cf1b3760623): `bridge.GetBuffBarInfo()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
