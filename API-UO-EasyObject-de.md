# UO.EasyObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Speichert den Objektnamen ohne interaktive Abfrage target.

## Genaue Syntax

```text
UO.EasyObject(name:Any) -> Unit
UO.EasyObject(name:Any, object:Any) -> Unit
```

## Parameter

- `name` — Der Datensatzname lautet runtime Objects und wird in String konvertiert.
- `object` — Optional serial/Link. Ohne sie wird GetLastObject gespeichert.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- State.Objects.Set ersetzt den Namenseintrag. Das Ein-Argument-Formular verwendet das zuletzt verwendete Objekt und nicht LastTarget. Die Anwesenheit eines Objekts in der Welt wird von diesem Zweig nicht separat überprüft.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Speichert den Objektnamen ohne interaktive Abfrage target. Zu diesem Zeitpunkt werden `GetLastObject` aufgerufen. Der Status von `Objects` wird gelesen oder geändert. State.Objects.Set ersetzt den Namenseintrag. Das Ein-Argument-Formular verwendet das zuletzt verwendete Objekt und nicht LastTarget. Die Anwesenheit eines Objekts in der Welt wird von diesem Zweig nicht separat überprüft.

```csharp
case "easyobject":
                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));
                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());
                    break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. GetLastObject

Die `GetLastObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetLastObject`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Letztes Objekt speichern

```vb
# Letztes Objekt speichern
#
# Speichert den Objektnamen ohne interaktive Abfrage target.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Der Name wird dem aktuellen LastObject gegeben.

    # Der Name wird dem aktuellen LastObject gegeben.
    UO.EasyObject('last-used')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Name wird dem aktuellen LastObject gegeben.

### Rette dich

```vb
# Rette dich
#
# Speichert den Objektnamen ohne interaktive Abfrage target.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Die Form mit zwei Argumenten behält den übergebenen serial bei.

    # Die Form mit zwei Argumenten behält den übergebenen serial bei.
    UO.EasyObject('me',UO.Self())
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Form mit zwei Argumenten behält den übergebenen serial bei.

### Temporären Eintrag löschen

```vb
# Temporären Eintrag löschen
#
# Speichert den Objektnamen ohne interaktive Abfrage target.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Forget löscht nur die gespeicherte Namenszuordnung.

    # Forget löscht nur die gespeicherte Namenszuordnung.
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Forget löscht nur die gespeicherte Namenszuordnung.

---

[ru](API-UO-EasyObject) · [en](API-UO-EasyObject-en) · [uk](API-UO-EasyObject-uk) · [de](API-UO-EasyObject-de) · [fr](API-UO-EasyObject-fr) · [it](API-UO-EasyObject-it) · [es](API-UO-EasyObject-es) · [zh-tw](API-UO-EasyObject-zh-tw) · [ja](API-UO-EasyObject-ja) · [ko](API-UO-EasyObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
