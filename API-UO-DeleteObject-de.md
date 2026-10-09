# UO.DeleteObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entfernt den gespeicherten Objektnamen aus der Tabelle runtime.

## Genaue Syntax

```text
UO.DeleteObject(name:String) -> Unit
```

## Parameter

- `name` — String-Name in Tabelle Objects; Nur dieser Eintrag wird gelöscht.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Wenn ein Name gefunden wird, wird der Eintrag gelöscht und eine Bestätigung gedruckt. Wenn der Name fehlt, wird die Meldung not found gedruckt. Das Serverobjekt und sein Inhalt werden nicht gelöscht.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. DeleteObject

Entfernt den gespeicherten Objektnamen aus der Tabelle runtime. Zu diesem Zeitpunkt werden `TryGet` und `Remove` aufgerufen. Wenn ein Name gefunden wird, wird der Eintrag gelöscht und eine Bestätigung gedruckt. Wenn der Name fehlt, wird die Meldung not found gedruckt. Das Serverobjekt und sein Inhalt werden nicht gelöscht.

```csharp
public void DeleteObject(string name)
        {
            if (objects.TryGet(name, out int value))
            {
                objects.Remove(name);
                SystemMessage($"Object {name} has been deleted");
            }
            else
                SystemMessage($"Object {name} not found");
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `DeleteObject`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Erstellten Namen löschen

```vb
# Erstellten Namen löschen
#
# Entfernt den gespeicherten Objektnamen aus der Tabelle runtime.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Es wird nur die Verbindung zwischen temporary und serial des Zeichens entfernt.

    # Es wird nur die Verbindung zwischen temporary und serial des Zeichens entfernt.
    UO.AddObject('temporary',UO.Self())
    UO.DeleteObject('temporary')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es wird nur die Verbindung zwischen temporary und serial des Zeichens entfernt.

### Fehlender Name

```vb
# Fehlender Name
#
# Entfernt den gespeicherten Objektnamen aus der Tabelle runtime.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Ein fehlender Name führt zu einer Diagnosemeldung.

    # Ein fehlender Name führt zu einer Diagnosemeldung.
    UO.DeleteObject('missing-example-name')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein fehlender Name führt zu einer Diagnosemeldung.

### Namen in Variable speichern

```vb
# Namen in Variable speichern
#
# Entfernt den gespeicherten Objektnamen aus der Tabelle runtime.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Die Variable String gibt den genauen Eintrag an, der gelöscht werden soll.

    # Die Variable String gibt den genauen Eintrag an, der gelöscht werden soll.
    VAR name = 'temporary'
    UO.AddObject(name,UO.Self())
    UO.DeleteObject(name)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Variable String gibt den genauen Eintrag an, der gelöscht werden soll.

---

[ru](API-UO-DeleteObject) · [en](API-UO-DeleteObject-en) · [uk](API-UO-DeleteObject-uk) · [de](API-UO-DeleteObject-de) · [fr](API-UO-DeleteObject-fr) · [it](API-UO-DeleteObject-it) · [es](API-UO-DeleteObject-es) · [zh-tw](API-UO-DeleteObject-zh-tw) · [ja](API-UO-DeleteObject-ja) · [ko](API-UO-DeleteObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
