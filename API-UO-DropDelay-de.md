# UO.DropDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest oder ändert die GrabDelay runtime-Verzögerung, die von Artikelübertragungen verwendet wird.

## Genaue Syntax

```text
UO.DropDelay() -> Any
UO.DropDelay(value:Any) -> Any
```

## Parameter

- `value` — Optionale Verzögerung in Millisekunden; bridge beschränkt sich auf 50..10000.

## Rückgabewert

Ohne Argument Integer mit aktuellem GrabDelay. Das Eingabeformular gibt Unit zurück, obwohl die Metadaten beider Formulare Any enthalten.

## Verhalten

- SetDropDelay und GetDropDelay verwenden State.GrabDelay. Die Einstellung gibt die Client-Verzögerung von Übertragungen an und nicht die Bestätigung ihres Abschlusses durch den Server.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest oder ändert die GrabDelay runtime-Verzögerung, die von Artikelübertragungen verwendet wird. Zu diesem Zeitpunkt werden `SetDropDelay` und `GetDropDelay` aufgerufen. SetDropDelay und GetDropDelay verwenden State.GrabDelay. Die Einstellung gibt die Client-Verzögerung von Übertragungen an und nicht die Bestätigung ihres Abschlusses durch den Server.

```csharp
case "dropdelay":
                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }
                    return new InjectionValue(bridge.GetDropDelay());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. SetDropDelay

Die `SetDropDelay`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Der Status von `GrabDelay` wird gelesen oder geändert.

```csharp
public void SetDropDelay(int value) => State.GrabDelay = Math.Clamp(value, 50, 10_000);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetDropDelay`.

#### 3. GetDropDelay

Die `GetDropDelay`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Der Status von `GrabDelay` wird gelesen oder geändert.

```csharp
public int GetDropDelay() => State.GrabDelay;
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetDropDelay`.

Ergebnis des externen Befehls: Ohne Argument Integer mit aktuellem GrabDelay. Das Eingabeformular gibt Unit zurück, obwohl die Metadaten beider Formulare Any enthalten.


## Beispiele

### Leseverzögerung

```vb
# Leseverzögerung
#
# Liest oder ändert die GrabDelay runtime-Verzögerung, die von Artikelübertragungen verwendet
# wird.
#
# Ohne Argument Integer mit aktuellem GrabDelay. Das Eingabeformular gibt Unit zurück, obwohl
# die Metadaten beider Formulare Any enthalten.

SUB Main()
    # Read gibt Millisekunden zurück.

    # Read gibt Millisekunden zurück.
    VAR ms = UO.DropDelay()
    UO.Print(STR(ms))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Read gibt Millisekunden zurück.

### Verzögerung einstellen

```vb
# Verzögerung einstellen
#
# Liest oder ändert die GrabDelay runtime-Verzögerung, die von Artikelübertragungen verwendet
# wird.
#
# Ohne Argument Integer mit aktuellem GrabDelay. Das Eingabeformular gibt Unit zurück, obwohl
# die Metadaten beider Formulare Any enthalten.

SUB Main()
    # Der Eintrag legt 250 ms fest.

    # Der Eintrag legt 250 ms fest.
    UO.DropDelay(250)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Eintrag legt 250 ms fest.

### Unterer Rand

```vb
# Unterer Rand
#
# Liest oder ändert die GrabDelay runtime-Verzögerung, die von Artikelübertragungen verwendet
# wird.
#
# Ohne Argument Integer mit aktuellem GrabDelay. Das Eingabeformular gibt Unit zurück, obwohl
# die Metadaten beider Formulare Any enthalten.

SUB Main()
    # Null ist auf 50 ms begrenzt, danach wird der vorherige Wert wiederhergestellt.

    # Null ist auf 50 ms begrenzt, danach wird der vorherige Wert wiederhergestellt.
    VAR previous = UO.DropDelay()
    UO.DropDelay(0)
    UO.Print(STR(UO.DropDelay()))
    UO.DropDelay(previous)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Null ist auf 50 ms begrenzt, danach wird der vorherige Wert wiederhergestellt.

---

[ru](API-UO-DropDelay) · [en](API-UO-DropDelay-en) · [uk](API-UO-DropDelay-uk) · [de](API-UO-DropDelay-de) · [fr](API-UO-DropDelay-fr) · [it](API-UO-DropDelay-it) · [es](API-UO-DropDelay-es) · [zh-tw](API-UO-DropDelay-zh-tw) · [ja](API-UO-DropDelay-ja) · [ko](API-UO-DropDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
