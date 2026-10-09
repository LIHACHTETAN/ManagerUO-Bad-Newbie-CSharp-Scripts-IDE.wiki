# UO.GetY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest das Y-Feld des geladenen Objekts oder des aktuellen Zeichens.

## Genaue Syntax

```text
UO.GetY() -> Integer
UO.GetY(ObjID:Any) -> Any
UO.GetY(id:Integer) -> Integer
UO.GetY(id:String) -> Integer
```

## Parameter

- `id` — Serial/ID-Objekt, nicht graphic/type. Nummer, hex-Zeichenfolge, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird von Exists überprüft. Das registrierte Formular ohne Argumente verwendet self.
- `ObjID` — Serial/ID-Objekt, nicht graphic/type. Nummer, hex-Zeichenfolge, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird von Exists überprüft. Das registrierte Formular ohne Argumente verwendet self.

## Rückgabewert

Integer – Koordinate Y. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch eine gültige Koordinate. Gemessen in Zellen für Weltobjekte; Dies sind keine Bildschirmpixel.

## Verhalten

- Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet.
- Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.
- Für eine Figur oder ein Objekt auf dem Boden ist dies die Weltkoordinate. Dem Artikel im Container X/Y wird eine Position innerhalb des Gumps zugewiesen; Der Befehl übersetzt sie nicht in die Weltkoordinaten des Besitzers.
- Die aktuelle Koordinate des Objekts wird gelesen. Schritte, die auf eine Bestätigung warten, werden durch diesen Befehl nicht in Routenberechnungen umgewandelt.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. GetY

Liest das Y-Feld des geladenen Objekts oder des aktuellen Zeichens.

Eingetragene Formulare:
```text
UO.GetY() -> Integer
UO.GetY(id:String) -> Integer
UO.GetY(id:Integer) -> Integer
UO.GetY(ObjID:Any) -> Any
```

Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet.

Getestetes Fragment C#:
```csharp
public int GetY() => GetY("self");
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetY`.

#### 2. GetY

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.

Getestetes Fragment C#:
```csharp
public int GetY(string id) => GetY(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetY`.

#### 3. GetY

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für eine Figur oder ein Objekt auf dem Boden ist dies die Weltkoordinate. Dem Gegenstand im Container X/Y wird eine Position innerhalb des Gumps zugewiesen; Der Befehl übersetzt sie nicht in die Weltkoordinaten des Besitzers.

Getestetes Fragment C#:
```csharp
public int GetY(int id) => bridge.GetY(id);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetY`.

#### 4. ExecuteClientApiCompatibility

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die aktuelle Koordinate des Objekts wird gelesen. Schritte, die auf eine Bestätigung warten, werden durch diesen Befehl nicht in Routenberechnungen umgewandelt.

Getestetes Fragment C#:
```csharp
case "gety": return new InjectionValue(bridge.GetY(Arg(0, bridge.Self)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 5. GetY

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die aktuelle Koordinate des Objekts wird gelesen. Schritte, die auf eine Bestätigung warten, werden durch diesen Befehl nicht in Routenberechnungen umgewandelt.

Getestetes Fragment C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetY`.

Integer – Koordinate Y. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch eine gültige Koordinate. Gemessen in Zellen für Weltobjekte; Dies sind keine Bildschirmpixel.


## Beispiele

### Lesen Sie Ihre Koordinate

```vb
# Lesen Sie Ihre Koordinate
#
# Liest das Y-Feld des geladenen Objekts oder des aktuellen Zeichens.
#
# Integer – Koordinate Y. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch
# gültige Koordinate. Gemessen in Zellen für Weltobjekte; Dies sind keine Bildschirmpixel.

SUB Main()
    # Das Formular ohne Argument wählt self, das aktuelle Zeichen.
    # position enthält die Koordinate Y, nicht serial.

    VAR position = UO.GetY()
    UO.Print('Y: ' + STR(position))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Formular ohne Argument wählt self, das aktuelle Zeichen.
- position enthält die Koordinate Y, nicht serial.

### Mit ausgewähltem Charakter vergleichen

```vb
# Mit ausgewähltem Charakter vergleichen
#
# Liest das Y-Feld des geladenen Objekts oder des aktuellen Zeichens.
#
# Integer – Koordinate Y. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch
# gültige Koordinate. Gemessen in Zellen für Weltobjekte; Dies sind keine Bildschirmpixel.

SUB Main()
    # lasttarget sollte auf einen geladenen Charakter oder Gegenstand auf dem Boden zeigen.
    # delta - Differenz entlang einer Achse. Es kommt nicht auf die Länge der Strecke an; Der Wert kann sein
    # negativ.

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetY(other) - UO.GetY()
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
# Liest das Y-Feld des geladenen Objekts oder des aktuellen Zeichens.
#
# Integer – Koordinate Y. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch
# gültige Koordinate. Gemessen in Zellen für Weltobjekte; Dies sind keine Bildschirmpixel.

SUB Main()
    # id="self" ist eine explizite Form der Zeichenauswahl. WAIT=500 Millisekunden.
    # Der Vergleich zeigt nur die Änderung der Y-Achse. Das Verändern einer anderen Achse oder das Drehen hier geht nicht
    # werden berücksichtigt.

    VAR before = UO.GetY('self')
    WAIT(500)
    VAR after = UO.GetY('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- id="self" ist eine explizite Form der Zeichenauswahl. WAIT=500 Millisekunden.
- Der Vergleich zeigt nur die Änderung der Y-Achse. Der Wechsel einer anderen Achse oder das Drehen wird hier nicht berücksichtigt.

---

[ru](API-UO-GetY) · [en](API-UO-GetY-en) · [uk](API-UO-GetY-uk) · [de](API-UO-GetY-de) · [fr](API-UO-GetY-fr) · [it](API-UO-GetY-it) · [es](API-UO-GetY-es) · [zh-tw](API-UO-GetY-zh-tw) · [ja](API-UO-GetY-ja) · [ko](API-UO-GetY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
