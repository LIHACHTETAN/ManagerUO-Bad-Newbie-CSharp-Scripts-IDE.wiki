# UO.GetZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest das Z-Feld des geladenen Objekts oder des aktuellen Zeichens.

## Genaue Syntax

```text
UO.GetZ() -> Integer
UO.GetZ(ObjID:Any) -> Any
UO.GetZ(id:Integer) -> Integer
UO.GetZ(id:String) -> Integer
```

## Parameter

- `id` — Serial/ID-Objekt, nicht graphic/type. Nummer, hex-Zeichenfolge, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird von Exists überprüft. Das registrierte Formular ohne Argumente verwendet self.
- `ObjID` — Serial/ID-Objekt, nicht graphic/type. Nummer, hex-Zeichenfolge, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird von Exists überprüft. Das registrierte Formular ohne Argumente verwendet self.

## Rückgabewert

Integer – Höhe von Z. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch eine gültige Koordinate. Die Höhe kann negativ sein; Dies ist keine Ausrüstungsschicht oder ein statischer Index.

## Verhalten

- Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet.
- Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.
- Für eine Figur oder ein Objekt auf dem Boden ist dies die Weltkoordinate. Dem Artikel im Container X/Y wird eine Position innerhalb des Gumps zugewiesen; Der Befehl übersetzt sie nicht in die Weltkoordinaten des Besitzers.
- Die aktuelle Koordinate des Objekts wird gelesen. Schritte, die auf eine Bestätigung warten, werden durch diesen Befehl nicht in Routenberechnungen umgewandelt.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. GetZ

Liest das Z-Feld des geladenen Objekts oder des aktuellen Zeichens.

Eingetragene Formulare:
```text
UO.GetZ() -> Integer
UO.GetZ(id:String) -> Integer
UO.GetZ(id:Integer) -> Integer
UO.GetZ(ObjID:Any) -> Any
```

Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet.

Getestetes Fragment C#:
```csharp
public int GetZ() => GetZ("self");
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetZ`.

#### 2. GetZ

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.

Getestetes Fragment C#:
```csharp
public int GetZ(string id) => GetZ(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetZ`.

#### 3. GetZ

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für eine Figur oder ein Objekt auf dem Boden ist dies die Weltkoordinate. Dem Gegenstand im Container X/Y wird eine Position innerhalb des Gumps zugewiesen; Der Befehl übersetzt sie nicht in die Weltkoordinaten des Besitzers.

Getestetes Fragment C#:
```csharp
public int GetZ(int id) => bridge.GetZ(id);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetZ`.

#### 4. ExecuteClientApiCompatibility

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die aktuelle Koordinate des Objekts wird gelesen. Schritte, die auf eine Bestätigung warten, werden durch diesen Befehl nicht in Routenberechnungen umgewandelt.

Getestetes Fragment C#:
```csharp
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 5. GetZ

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die aktuelle Koordinate des Objekts wird gelesen. Schritte, die auf eine Bestätigung warten, werden durch diesen Befehl nicht in Routenberechnungen umgewandelt.

Getestetes Fragment C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetZ`.

Integer – Höhe von Z. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch eine gültige Koordinate. Die Höhe kann negativ sein; Dies ist keine Ausrüstungsschicht oder ein statischer Index.


## Beispiele

### Lesen Sie Ihre Koordinate

```vb
# Lesen Sie Ihre Koordinate
#
# Liest das Z-Feld des geladenen Objekts oder des aktuellen Zeichens.
#
# Integer – Höhe von Z. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch akzeptabel
# koordinieren. Die Höhe kann negativ sein; Dies ist keine Ausrüstungsschicht oder ein statischer Index.

SUB Main()
    # Das Formular ohne Argument wählt self, das aktuelle Zeichen.
    # position enthält die Höhe von Z, nicht serial.

    VAR position = UO.GetZ()
    UO.Print('Z: ' + STR(position))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Formular ohne Argument wählt self, das aktuelle Zeichen.
- position enthält die Höhe von Z, nicht serial.

### Mit ausgewähltem Charakter vergleichen

```vb
# Mit ausgewähltem Charakter vergleichen
#
# Liest das Z-Feld des geladenen Objekts oder des aktuellen Zeichens.
#
# Integer – Höhe von Z. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch akzeptabel
# koordinieren. Die Höhe kann negativ sein; Dies ist keine Ausrüstungsschicht oder ein statischer Index.

SUB Main()
    # lasttarget sollte auf einen geladenen Charakter oder Gegenstand auf dem Boden zeigen.
    # delta - Differenz entlang einer Achse. Es kommt nicht auf die Länge der Strecke an; Der Wert kann sein
    # negativ.

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetZ(other) - UO.GetZ()
        UO.Print('Difference: ' + STR(delta))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- lasttarget sollte auf einen geladenen Charakter oder Gegenstand auf dem Boden zeigen.
- delta - Differenz entlang einer Achse. Es kommt nicht auf die Länge der Strecke an; Der Wert kann negativ sein.

### Merken Sie sich den Punkt und vergleichen Sie ihn später

```vb
# Merken Sie sich den Punkt und vergleichen Sie ihn später
#
# Liest das Z-Feld des geladenen Objekts oder des aktuellen Zeichens.
#
# Integer – Höhe von Z. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch akzeptabel
# koordinieren. Die Höhe kann negativ sein; Dies ist keine Ausrüstungsschicht oder ein statischer Index.

SUB Main()
    # id="self" ist eine explizite Form der Zeichenauswahl. WAIT=500 Millisekunden.
    # Der Vergleich zeigt nur die Änderung der Z-Achse. Das Verändern einer anderen Achse oder das Drehen hier geht nicht
    # werden berücksichtigt.

    VAR before = UO.GetZ('self')
    WAIT(500)
    VAR after = UO.GetZ('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- id="self" ist eine explizite Form der Zeichenauswahl. WAIT=500 Millisekunden.
- Der Vergleich zeigt nur die Änderung der Z-Achse. Der Wechsel einer anderen Achse oder das Drehen wird hier nicht berücksichtigt.

---

[ru](API-UO-GetZ) · [en](API-UO-GetZ-en) · [uk](API-UO-GetZ-uk) · [de](API-UO-GetZ-de) · [fr](API-UO-GetZ-fr) · [it](API-UO-GetZ-it) · [es](API-UO-GetZ-es) · [zh-tw](API-UO-GetZ-zh-tw) · [ja](API-UO-GetZ-ja) · [ko](API-UO-GetZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
