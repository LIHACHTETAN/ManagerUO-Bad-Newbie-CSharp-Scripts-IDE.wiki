# UO.GetBuffBarInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt einen Schnappschuss buff icons des aktuellen Charakters zurück.

## Genaue Syntax

```text
UO.GetBuffBarInfo() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Array Zeilen im Format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 für Timer=uint.MaxValue; andernfalls max(0,Timer-Time.Ticks). Keine Zeichen/Symbole – leeres Array.

## Verhalten

- Die Daten werden von Player.BuffIcons.Values übernommen, ohne dass eine Anfrage an den Server gestellt wird. Der remainingMilliseconds-Wert bezieht sich auf den Client-Timer und ist möglicherweise veraltet. -1 weist auf einen unbegrenzten Timer und nicht auf einen Fehler hin. Text kann | enthalten Daher wird nicht erwartet, dass es genau vier Primwörter gibt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Gibt einen Schnappschuss buff icons des aktuellen Charakters zurück. Zu diesem Zeitpunkt werden `GetBuffBarInfo` aufgerufen. Die Daten werden von Player.BuffIcons.Values übernommen, ohne dass eine Anfrage an den Server gestellt wird. Der remainingMilliseconds-Wert bezieht sich auf den Client-Timer und ist möglicherweise veraltet. -1 weist auf einen unbegrenzten Timer und nicht auf einen Fehler hin. Text kann | enthalten Daher wird nicht erwartet, dass es genau vier Primwörter gibt.

```csharp
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. StringArray

Die `StringArray`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `StringArray`.

#### 3. StringArray

Die `StringArray`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `StringArray`.

#### 4. GetBuffBarInfo

Die `GetBuffBarInfo`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string[] GetBuffBarInfo() => Invoke(() => _world.Player?.BuffIcons.Values
            .Select(buff => string.Join("|",
                (int)buff.Type,
                buff.Graphic,
                buff.Timer == uint.MaxValue ? -1 : Math.Max(0L, buff.Timer - Time.Ticks),
                buff.Text ?? string.Empty))
            .ToArray() ?? Array.Empty<string>());
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetBuffBarInfo`.

Ergebnis des externen Befehls: Array Zeilen im Format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 für Timer=uint.MaxValue; andernfalls max(0,Timer-Time.Ticks). Keine Zeichen/Symbole – leeres Array.


## Beispiele

### Schnappschuss anzeigen buff bar

```vb
# Schnappschuss anzeigen buff bar
#
# Gibt einen Schnappschuss buff icons des aktuellen Charakters zurück.
#
# Array Zeilen im Format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 für
# Timer=uint.MaxValue; andernfalls max(0,Timer-Time.Ticks). Keine Zeichen/Symbole – leeres
# Array.

SUB Main()
    # Jede Zeile enthält type, graphic, den Rest des Timers und Text.

    # Jede Zeile enthält type, graphic, den Rest des Timers und Text.
    VAR buffs = UO.GetBuffBarInfo()
    FOR i = 0 TO GetArrayLength(buffs)-1
        UO.Print(buffs[i])
    NEXT
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Jede Zeile enthält type, graphic, den Rest des Timers und Text.

### Anzahl der bekannten buffs

```vb
# Anzahl der bekannten buffs
#
# Gibt einen Schnappschuss buff icons des aktuellen Charakters zurück.
#
# Array Zeilen im Format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 für
# Timer=uint.MaxValue; andernfalls max(0,Timer-Time.Ticks). Keine Zeichen/Symbole – leeres
# Array.

SUB Main()
    # Die Größe spiegelt die aktuellen Client-Symbole wider.

    # Die Größe spiegelt die aktuellen Client-Symbole wider.
    VAR buffs = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(buffs)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Größe spiegelt die aktuellen Client-Symbole wider.

### Frischer Schuss nach einer Pause

```vb
# Frischer Schuss nach einer Pause
#
# Gibt einen Schnappschuss buff icons des aktuellen Charakters zurück.
#
# Array Zeilen im Format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 für
# Timer=uint.MaxValue; andernfalls max(0,Timer-Time.Ticks). Keine Zeichen/Symbole – leeres
# Array.

SUB Main()
    # Der neue Aufruf liest den aktuellen Satz erneut; Das alte Array bleibt eine Momentaufnahme.

    # Der neue Aufruf liest den aktuellen Satz erneut; Das alte Array bleibt eine Momentaufnahme.
    VAR before = UO.GetBuffBarInfo()
    WAIT(1000)
    VAR after = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(before))+' '+STR(GetArrayLength(after)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der neue Aufruf liest den aktuellen Satz erneut; Das alte Array bleibt eine Momentaufnahme.

---

[ru](API-UO-GetBuffBarInfo) · [en](API-UO-GetBuffBarInfo-en) · [uk](API-UO-GetBuffBarInfo-uk) · [de](API-UO-GetBuffBarInfo-de) · [fr](API-UO-GetBuffBarInfo-fr) · [it](API-UO-GetBuffBarInfo-it) · [es](API-UO-GetBuffBarInfo-es) · [zh-tw](API-UO-GetBuffBarInfo-zh-tw) · [ja](API-UO-GetBuffBarInfo-ja) · [ko](API-UO-GetBuffBarInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
