# UO.ClientMarkChar

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Aktualisiert die Client-Labels LastTarget und/oder LastAttack.

## Genaue Syntax

```text
UO.ClientMarkChar(actionIndex:Any, id:Any) -> Unit
```

## Parameter

- `actionIndex` — Integer: 1 - LastTarget; 2 - LastAttack; 3 - beides. Andere Werte geben einen Fehler aus.
- `id` — Serial-Objekt oder unterstützter Name self/backpack/lasttarget/gespeichertes Objekt; Numerische Zeichenfolgen und 0x-Zeichenfolgen sind von runtime zulässig.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- ClientMarkChar ändert gespeicherte Ziele, ohne einen Angriff zu senden oder auf den Server target zu antworten. Nachfolgende Befehle können die neue Bezeichnung verwenden.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ClientMarkChar

Aktualisiert die Client-Labels LastTarget und/oder LastAttack. Zu diesem Zeitpunkt werden `ClientMarkChar` aufgerufen. ClientMarkChar modifiziert gespeicherte Ziele, ohne einen Angriff zu senden oder auf den Server target zu antworten. Nachfolgende Befehle können die neue Bezeichnung verwenden.

```csharp
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)
            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ClientMarkChar`.

#### 2. ClientMarkChar

Die `ClientMarkChar`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void ClientMarkChar(int actionIndex, int id) => Invoke(() =>
        {
            if (actionIndex is 1 or 3)
            {
                _world.TargetManager.LastTargetInfo.SetEntity((uint)id);
            }
            if (actionIndex is 2 or 3)
            {
                _world.TargetManager.LastAttack = (uint)id;
            }
            if (actionIndex < 1 || actionIndex > 3)
            {
                Error("UO.ClientMarkChar: ActionIndex must be 1 (LastTarget), 2 (LastAttack), or 3 (both)");
            }
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ClientMarkChar`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Aktualisieren Sie LastTarget

```vb
# Aktualisieren Sie LastTarget
#
# Aktualisiert die Client-Labels LastTarget und/oder LastAttack.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Das gespeicherte Ziel wird zu Ihrem eigenen Charakter.

    # Das gespeicherte Ziel wird zu Ihrem eigenen Charakter.
    UO.ClientMarkChar(1,'self')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das gespeicherte Ziel wird zu Ihrem eigenen Charakter.

### Aktualisieren Sie beide Labels

```vb
# Aktualisieren Sie beide Labels
#
# Aktualisiert die Client-Labels LastTarget und/oder LastAttack.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Letzteres Ziel wird für beide Client-Tags verwendet.

    # Letzteres Ziel wird für beide Client-Tags verwendet.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.ClientMarkChar(3,target)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Letzteres Ziel wird für beide Client-Tags verwendet.

### Falsche Aktion

```vb
# Falsche Aktion
#
# Aktualisiert die Client-Labels LastTarget und/oder LastAttack.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Null ist nicht Teil des Aktionssatzes und führt zu einer Fehlermeldung.

    # Null ist nicht Teil des Aktionssatzes und führt zu einer Fehlermeldung.
    UO.ClientMarkChar(0,'self')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Null ist nicht Teil des Aktionssatzes und führt zu einer Fehlermeldung.

---

[ru](API-UO-ClientMarkChar) · [en](API-UO-ClientMarkChar-en) · [uk](API-UO-ClientMarkChar-uk) · [de](API-UO-ClientMarkChar-de) · [fr](API-UO-ClientMarkChar-fr) · [it](API-UO-ClientMarkChar-it) · [es](API-UO-ClientMarkChar-es) · [zh-tw](API-UO-ClientMarkChar-zh-tw) · [ja](API-UO-ClientMarkChar-ja) · [ko](API-UO-ClientMarkChar-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
