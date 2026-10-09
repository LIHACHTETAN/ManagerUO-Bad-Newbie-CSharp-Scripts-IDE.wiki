# UO.Dye

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Verwendet den übertragenen Farbgegenstand; Mit dem zweiten Argument wird das Objekt wait-target voreingestellt.

## Genaue Syntax

```text
UO.Dye(dyeObject:Any) -> Unit
UO.Dye(dyeObject:Any, target:Any) -> Unit
```

## Parameter

- `dyeObject` — Serial-Objekt oder unterstützter Name self/backpack/lasttarget/gespeichertes Objekt; Numerische Zeichenfolgen und 0x-Zeichenfolgen sind von runtime zulässig.
- `target` — Optionales Objekt/serial des nächsten Ziels. Ohne das zweite Argument wird kein neues Ziel gesetzt.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Das Formular mit zwei Argumenten ruft zuerst WaitTargetObject(target) und dann UseObject(dyeObject) auf. Die Ein-Argument-Formular verwendet nur das Subjekt. Dies ist das Senden von Aktionen; Farbe, Färberecht und Gesamtmenge werden vom Server bestimmt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Verwendet den übertragenen Farbgegenstand; Mit dem zweiten Argument wird das Objekt wait-target voreingestellt. Zu diesem Zeitpunkt werden `WaitTargetObject`, `UseObject` und `GetLastObject` aufgerufen. Das Formular mit zwei Argumenten ruft zuerst WaitTargetObject(target) und dann UseObject(dyeObject) auf. Die Ein-Argument-Formular verwendet nur das Subjekt. Dies ist das Senden von Aktionen; Farbe, Färberecht und Gesamtmenge werden vom Server bestimmt.

```csharp
case "dye":
                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));
                    bridge.UseObject(Arg(0, bridge.GetLastObject()));
                    break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. WaitTargetObject

Die `WaitTargetObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `QueueTarget` aufgerufen.

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WaitTargetObject`.

#### 3. WaitTargetObject

Die `WaitTargetObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `QueueTarget` aufgerufen.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WaitTargetObject`.

#### 4. UseObject

Die `UseObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void UseObject(int id) => Invoke(() => GameActions.DoubleClick(_world, (uint)id));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UseObject`.

#### 5. GetLastObject

Die `GetLastObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetLastObject`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Verwenden Sie einen Farbartikel

```vb
# Verwenden Sie einen Farbartikel
#
# Verwendet den übertragenen Farbgegenstand; Mit dem zweiten Argument wird das Objekt
# wait-target voreingestellt.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Ein Aufruf mit einem Argument gibt kein Ziel an.

    # Ein Aufruf mit einem Argument gibt kein Ziel an.
    VAR dye = UO.LastObject()
    IF UO.Exists(dye) THEN
        UO.Dye(dye)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein Aufruf mit einem Argument gibt kein Ziel an.

### Färben Sie das ausgewählte Ziel

```vb
# Färben Sie das ausgewählte Ziel
#
# Verwendet den übertragenen Farbgegenstand; Mit dem zweiten Argument wird das Objekt
# wait-target voreingestellt.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Target wird vor dem Doppelklick auf dye platziert.

    # Target wird vor dem Doppelklick auf dye platziert.
    VAR dye = UO.LastObject()
    VAR target = UO.LastTarget()
    IF UO.Exists(dye) AND UO.Exists(target) THEN
        UO.Dye(dye,target)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Target wird vor dem Doppelklick auf dye platziert.

### Gespeicherte Namen

```vb
# Gespeicherte Namen
#
# Verwendet den übertragenen Farbgegenstand; Mit dem zweiten Argument wird das Objekt
# wait-target voreingestellt.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Das Beispiel verwendet die zuvor gespeicherten Namen dye und cloth.

    # Das Beispiel verwendet die zuvor gespeicherten Namen dye und cloth.
    IF UO.Exists('dye') AND UO.Exists('cloth') THEN
        UO.Dye('dye','cloth')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Beispiel verwendet die zuvor gespeicherten Namen dye und cloth.

---

[ru](API-UO-Dye) · [en](API-UO-Dye-en) · [uk](API-UO-Dye-uk) · [de](API-UO-Dye-de) · [fr](API-UO-Dye-fr) · [it](API-UO-Dye-it) · [es](API-UO-Dye-es) · [zh-tw](API-UO-Dye-zh-tw) · [ja](API-UO-Dye-ja) · [ko](API-UO-Dye-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
