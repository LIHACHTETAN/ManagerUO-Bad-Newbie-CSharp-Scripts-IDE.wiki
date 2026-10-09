# UO.AddObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Speichert ein benanntes serial-Objekt zur späteren Verwendung durch Skripts. Die Form mit zwei Argumenten gibt das Objekt sofort an; Ein Argument löst die Auswahl eines Objekts durch den Cursor aus.

## Genaue Syntax

```text
UO.AddObject(name:Any, objectRawId:Any) -> Unit
UO.AddObject(name:String) -> Unit
```

## Parameter

- `name` — Nicht leerer Name, unter dem das Objekt in runtime verfügbar sein wird.
- `objectRawId` — serial oder ein bereits gespeicherter Objektname. Die Ein-Argument-Überladung akzeptiert diesen Parameter nicht, sondern fordert stattdessen die Auswahl eines Objekts an.

## Rückgabewert

`Unit`. Überprüfen Sie die gespeicherte Bindung, indem Sie das Objekt anhand seines Namens lesen. Der Aufruf gibt kein serial zurück.

## Verhalten

- Bei zwei Argumenten löst runtime `objectRawId` auf und speichert serial unter `name`. Mit einem Argument fordert der Client eine Objektauswahl an: Das Element oder mobile wird ausgewählt, nicht jedoch die Kartenzelle. Vor der Auswahl wird die vorherige Bindung mit demselben Namen gelöscht; Durch Abbrechen/Verlieren des Cursors wird dieser nicht wiederhergestellt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. AddObject

Speichert ein benanntes serial-Objekt zur späteren Verwendung durch Skripts. Die Form mit zwei Argumenten gibt das Objekt sofort an; Ein Argument löst die Auswahl eines Objekts durch den Cursor aus. Bei zwei Argumenten löst runtime `objectRawId` auf und speichert serial unter `name`. Mit einem Argument fordert der Client eine Objektauswahl an: Das Element oder mobile wird ausgewählt, nicht jedoch die Kartenzelle. Vor der Auswahl wird die vorherige Bindung mit demselben Namen gelöscht; Durch Abbrechen/Verlieren des Cursors wird dieser nicht wiederhergestellt.

```csharp
public void AddObject(InjectionValue name, InjectionValue objectRawId) 
            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `AddObject`.

#### 2. AddObject

Die `AddObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Set` aufgerufen.

```csharp
public void AddObject(string name, int id)
            => objects.Set(name, id);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `AddObject`.

#### 3. AddObject

Die `AddObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `AddObject` aufgerufen.

```csharp
public void AddObject(string name)
        {
            SystemMessage($"What is {name}");
            bridge.AddObject(name);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `AddObject`.

#### 4. AddObject

Die `AddObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Der Status von `Objects` wird gelesen oder geändert.

```csharp
public void AddObject(string name)
        {
            if (string.IsNullOrWhiteSpace(name) || _runtime == null)
            {
                Error("UO.AddObject: object name is empty");
                return;
            }

            _runtime.State.Objects.Remove(name);
            GameObject result = SelectObject();
            if (result is Entity entity)
            {
                _runtime.SetObject(name, (int)entity.Serial);
                ReportStatus($"Object '{name}' = 0x{entity.Serial:X8}");
            }
            else if (result != null)
                Error("UO.AddObject: select an item or mobile, not a map tile");
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `AddObject`.

Externes Befehlsergebnis: `Unit`. Überprüfen Sie die gespeicherte Bindung, indem Sie das Objekt anhand seines Namens lesen. Der Aufruf gibt kein serial zurück.


## Beispiele

### Speichern Sie serial eines bekannten Artikels unter einem geeigneten Namen.

```vb
# Speichern Sie serial eines bekannten Artikels unter einem geeigneten Namen.
#
# Speichert ein benanntes serial-Objekt zur späteren Verwendung durch Skripts. Die Form mit zwei
# Argumenten gibt das Objekt sofort an; Ein Argument löst die Auswahl eines Objekts durch den
# Cursor aus.
#
# `Unit`. Überprüfen Sie die gespeicherte Bindung, indem Sie das Objekt anhand seines Namens
# lesen. Der Aufruf gibt kein serial zurück.

SUB Main()
    # Speichern Sie serial eines bekannten Artikels unter einem geeigneten Namen.

    # Speichern Sie serial eines bekannten Artikels unter einem geeigneten Namen.
    UO.AddObject('supplyBox', '0x40012345')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Speichern Sie serial eines bekannten Artikels unter einem geeigneten Namen.

### Fordern Sie mit dem Cursor die Auswahl eines Artikels oder mobile an und nennen Sie ihn target.

```vb
# Fordern Sie mit dem Cursor die Auswahl eines Artikels oder mobile an und nennen Sie ihn
# target.
#
# Speichert ein benanntes serial-Objekt zur späteren Verwendung durch Skripts. Die Form mit zwei
# Argumenten gibt das Objekt sofort an; Ein Argument löst die Auswahl eines Objekts durch den
# Cursor aus.
#
# `Unit`. Überprüfen Sie die gespeicherte Bindung, indem Sie das Objekt anhand seines Namens
# lesen. Der Aufruf gibt kein serial zurück.

SUB Main()
    # Fordern Sie mit dem Cursor die Auswahl eines Artikels oder mobile an und nennen Sie ihn
    # target.

    # Fordern Sie mit dem Cursor die Auswahl eines Artikels oder mobile an und nennen Sie ihn target.
    UO.AddObject('target')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Fordern Sie mit dem Cursor die Auswahl eines Artikels oder mobile an und nennen Sie ihn target.

### Durch erneutes Speichern des Namens wird die Bindung durch ein neues serial ersetzt.

```vb
# Durch erneutes Speichern des Namens wird die Bindung durch ein neues serial ersetzt.
#
# Speichert ein benanntes serial-Objekt zur späteren Verwendung durch Skripts. Die Form mit zwei
# Argumenten gibt das Objekt sofort an; Ein Argument löst die Auswahl eines Objekts durch den
# Cursor aus.
#
# `Unit`. Überprüfen Sie die gespeicherte Bindung, indem Sie das Objekt anhand seines Namens
# lesen. Der Aufruf gibt kein serial zurück.

SUB Main()
    # Durch erneutes Speichern des Namens wird die Bindung durch ein neues serial ersetzt.

    # Durch erneutes Speichern des Namens wird die Bindung durch ein neues serial ersetzt.
    VAR selectedSerial = '0x40012345'
    UO.AddObject('supplyBox', selectedSerial)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Durch erneutes Speichern des Namens wird die Bindung durch ein neues serial ersetzt.

---

[ru](API-UO-AddObject) · [en](API-UO-AddObject-en) · [uk](API-UO-AddObject-uk) · [de](API-UO-AddObject-de) · [fr](API-UO-AddObject-fr) · [it](API-UO-AddObject-it) · [es](API-UO-AddObject-es) · [zh-tw](API-UO-AddObject-zh-tw) · [ja](API-UO-AddObject-ja) · [ko](API-UO-AddObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
