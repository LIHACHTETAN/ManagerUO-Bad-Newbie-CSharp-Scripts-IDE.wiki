# UO.ClickOnObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sendet einen einzelnen Klick auf ein Objekt über GameActions.SingleClick.

## Genaue Syntax

```text
UO.ClickOnObject(ObjID:Any) -> Unit
```

## Parameter

- `ObjID` — Serial-Objekt oder unterstützter Name self/backpack/lasttarget/gespeichertes Objekt; Numerische Zeichenfolgen und 0x-Zeichenfolgen sind von runtime zulässig.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Click Löst den Link über auf ObjectChecked. ClickOnObject erste Verwendungen Arg Für serial und Anrufe Click(int). Hierbei handelt es sich nicht um eine Bitte um die Unterschrift/Informationen der Entität DoubleClick und den Artikel nicht verwenden. Die Serverantwort kommt asynchron.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Sendet einen einzelnen Klick auf ein Objekt per GameActions.SingleClick. Click Löst den Link über auf ObjectChecked. ClickOnObject erste Verwendungen Arg Für serial und Anrufe Click(int). Hierbei handelt es sich nicht um eine Bitte um die Unterschrift/Informationen der Entität DoubleClick und den Artikel nicht verwenden. Die Serverantwort kommt asynchron.

```csharp
case "clickonobject": Click(Arg(0)); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. Click

Die `Click`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Click`.

#### 3. Click

Die `Click`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Click` aufgerufen.

```csharp
public void Click(int id) => bridge.Click(id);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Click`.

#### 4. Click

Die `Click`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void Click(int id) => Invoke(() => GameActions.SingleClick(_world, (uint)id));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Click`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Klicken Sie auf den Charakter

```vb
# Klicken Sie auf den Charakter
#
# Sendet einen einzelnen Klick auf ein Objekt über GameActions.SingleClick.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Ein einzelner Klick wird an self gesendet.

    # Ein einzelner Klick wird an self gesendet.
    UO.ClickOnObject('self')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein einzelner Klick wird an self gesendet.

### Klicken Sie auf das letzte Ziel

```vb
# Klicken Sie auf das letzte Ziel
#
# Sendet einen einzelnen Klick auf ein Objekt über GameActions.SingleClick.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Vor dem Senden wird die lokale Existenz des Ziels überprüft.

    # Vor dem Senden wird die lokale Existenz des Ziels überprüft.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.ClickOnObject(target)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Vor dem Senden wird die lokale Existenz des Ziels überprüft.

### Klicken Sie auf den Rucksack

```vb
# Klicken Sie auf den Rucksack
#
# Sendet einen einzelnen Klick auf ein Objekt über GameActions.SingleClick.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Ein einzelner Klick auf einen Rucksack öffnet ihn nicht wie ein Doppelklick.

    # Ein einzelner Klick auf einen Rucksack öffnet ihn nicht wie ein Doppelklick.
    VAR bag = UO.Backpack()
    IF bag <> 0 THEN
        UO.ClickOnObject(bag)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein einzelner Klick auf einen Rucksack öffnet ihn nicht wie ein Doppelklick.

---

[ru](API-UO-ClickOnObject) · [en](API-UO-ClickOnObject-en) · [uk](API-UO-ClickOnObject-uk) · [de](API-UO-ClickOnObject-de) · [fr](API-UO-ClickOnObject-fr) · [it](API-UO-ClickOnObject-it) · [es](API-UO-ClickOnObject-es) · [zh-tw](API-UO-ClickOnObject-zh-tw) · [ja](API-UO-ClickOnObject-ja) · [ko](API-UO-ClickOnObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
