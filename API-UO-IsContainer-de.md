# UO.IsContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft das Flag Container im Grafiktyp tiledata des geladenen Elements.

## Genaue Syntax

```text
UO.IsContainer(ObjID:Any) -> Integer
```

## Parameter

- `ObjID` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target.

## Rückgabewert

Integer 1 – ein bekannter Artikel hat das Containerattribut in seinen graphic-Daten. Integer 0 – es gibt kein solches Zeichen, das Objekt ist mobile, unbekannt oder gelöscht. Dabei handelt es sich nicht um die Anzahl der Dinge im Behälter, nicht um ein Zeichen eines offenen Deckels und nicht um eine Bestätigung des Zugriffs auf den Inhalt.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Überprüft das Flag Container im Grafiktyp tiledata des geladenen Elements.

Eingetragene Formulare:
```text
UO.IsContainer(ObjID:Any) -> Integer
```

Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.

Getestetes Fragment C#:
```csharp
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. IsContainer

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

Getestetes Fragment C#:
```csharp
public int IsContainer(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.ItemData.IsContainer == true ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsContainer`.

Integer 1 – ein bekannter Artikel hat das Containerattribut in seinen graphic-Daten. Integer 0 – es gibt kein solches Zeichen, das Objekt ist mobile, unbekannt oder gelöscht. Dabei handelt es sich nicht um die Anzahl der Dinge im Behälter, nicht um ein Zeichen eines offenen Deckels und nicht um eine Bestätigung des Zugriffs auf den Inhalt.


## Beispiele

### Überprüfen Sie den zuletzt verwendeten Artikel

```vb
# Überprüfen Sie den zuletzt verwendeten Artikel
#
# Überprüft das Flag Container im Grafiktyp tiledata des geladenen Elements.
#
# Integer 1 – ein bekanntes Element hat das Containerattribut in seinen graphic-Daten. Integer 0 —
# Es gibt kein solches Zeichen, das Objekt ist mobile, unbekannt oder gelöscht. Es kommt nicht auf die Anzahl der Dinge an
# Behältnis, kein Zeichen eines geöffneten Gummis und keine Bestätigung des Zugriffs auf den Inhalt.

SUB Main()
    # item ist das serial des Objekts lastobject, nicht sein type.
    # Der Befehl liest nur das Containerattribut und öffnet es nicht.

    VAR item = UO.GetSerial('lastobject')
    IF UO.IsContainer(item) THEN
        UO.Print('Known container: ' + item)
    ELSE
        UO.Print('Not a known container')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- item ist das serial des Objekts lastobject, nicht sein type.
- Der Befehl liest nur das Containerattribut und öffnet es nicht.

### Wählen Sie vor der Suche den Container aus

```vb
# Wählen Sie vor der Suche den Container aus
#
# Überprüft das Flag Container im Grafiktyp tiledata des geladenen Elements.
#
# Integer 1 – ein bekanntes Element hat das Containerattribut in seinen graphic-Daten. Integer 0 —
# Es gibt kein solches Zeichen, das Objekt ist mobile, unbekannt oder gelöscht. Es kommt nicht auf die Anzahl der Dinge an
# Behältnis, kein Zeichen eines geöffneten Gummis und keine Bestätigung des Zugriffs auf den Inhalt.

SUB Main()
    # bag muss vorab ausgewählt werden und der Inhalt muss dem Kunden bekannt sein.
    # FindType erhält type-Gold, alle hue- und serial-Container. Ein leeres Ergebnis beweist nicht
    # dass der Servercontainer leer ist.

    VAR bag = UO.GetSerial('lasttarget')
    IF UO.IsContainer(bag) THEN
        VAR found = UO.FindType(0x0EED, -1, bag)
        UO.Print('Known gold item: ' + found)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- bag muss vorab ausgewählt werden und der Inhalt muss dem Kunden bekannt sein.
- FindType erhält type-Gold, alle hue- und serial-Container. Ein leeres Ergebnis beweist nicht, dass der Servercontainer leer ist.

### Überprüfen Sie die Verfügbarkeit und Einstufung separat

```vb
# Überprüfen Sie die Verfügbarkeit und Einstufung separat
#
# Überprüft das Flag Container im Grafiktyp tiledata des geladenen Elements.
#
# Integer 1 – ein bekanntes Element hat das Containerattribut in seinen graphic-Daten. Integer 0 —
# Es gibt kein solches Zeichen, das Objekt ist mobile, unbekannt oder gelöscht. Es kommt nicht auf die Anzahl der Dinge an
# Behältnis, kein Zeichen eines geöffneten Gummis und keine Bestätigung des Zugriffs auf den Inhalt.

SUB Main()
    # Exists und IsContainer beantworten unterschiedliche Fragen zum gleichen serial.
    # Wenn tiledata ungeeignet oder noch nicht verfügbar ist, kann die Klassifizierung von der erwarteten abweichen; nicht
    # Verwenden Sie es als Überprüfung der Rechte an der Truhe.

    VAR bag = UO.GetSerial('backpack')
    VAR exists = UO.Exists(bag)
    VAR container = UO.IsContainer(bag)
    UO.Print('Loaded: ' + STR(exists))
    UO.Print('Container flag: ' + STR(container))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Exists und IsContainer beantworten unterschiedliche Fragen zum gleichen serial.
- Wenn tiledata ungeeignet oder noch nicht verfügbar ist, kann die Klassifizierung von der erwarteten abweichen; Verwenden Sie es nicht zur Überprüfung der Brustrechte.

---

[ru](API-UO-IsContainer) · [en](API-UO-IsContainer-en) · [uk](API-UO-IsContainer-uk) · [de](API-UO-IsContainer-de) · [fr](API-UO-IsContainer-fr) · [it](API-UO-IsContainer-it) · [es](API-UO-IsContainer-es) · [zh-tw](API-UO-IsContainer-zh-tw) · [ja](API-UO-IsContainer-ja) · [ko](API-UO-IsContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
