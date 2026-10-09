# UO.GetX

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest das X-Feld des geladenen Objekts oder des aktuellen Zeichens.

## Genaue Syntax

```text
UO.GetX() -> Integer
UO.GetX(ObjID:Any) -> Any
UO.GetX(id:Integer) -> Integer
UO.GetX(id:String) -> Integer
```

## Parameter

- `id` — Serial/ID-Objekt, nicht graphic/type. Nummer, hex-Zeichenfolge, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird von Exists überprüft. Das registrierte Formular ohne Argumente verwendet self.
- `ObjID` — Serial/ID-Objekt, nicht graphic/type. Nummer, hex-Zeichenfolge, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird von Exists überprüft. Das registrierte Formular ohne Argumente verwendet self.

## Rückgabewert

Integer – Koordinate X. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch eine gültige Koordinate. Gemessen in Zellen für Weltobjekte; Dies sind keine Bildschirmpixel.

## Verhalten

- Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet.
- Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.
- Für eine Figur oder ein Objekt auf dem Boden ist dies die Weltkoordinate. Dem Artikel im Container X/Y wird eine Position innerhalb des Gumps zugewiesen; Der Befehl übersetzt sie nicht in die Weltkoordinaten des Besitzers.
- Die aktuelle Koordinate des Objekts wird gelesen. Schritte, die auf eine Bestätigung warten, werden durch diesen Befehl nicht in Routenberechnungen umgewandelt.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. GetX

Liest das X-Feld des geladenen Objekts oder des aktuellen Zeichens.

Eingetragene Formulare:
```text
UO.GetX() -> Integer
UO.GetX(id:String) -> Integer
UO.GetX(id:Integer) -> Integer
UO.GetX(ObjID:Any) -> Any
```

Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet.

Getestetes Fragment C#:
```csharp
public int GetX() => GetX("self");
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetX`.

#### 2. GetX

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.

Getestetes Fragment C#:
```csharp
public int GetX(string id) => GetX(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetX`.

#### 3. GetX

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für eine Figur oder ein Objekt auf dem Boden ist dies die Weltkoordinate. Dem Gegenstand im Container X/Y wird eine Position innerhalb des Gumps zugewiesen; Der Befehl übersetzt sie nicht in die Weltkoordinaten des Besitzers.

Getestetes Fragment C#:
```csharp
public int GetX(int id) => bridge.GetX(id);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetX`.

#### 4. ExecuteClientApiCompatibility

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die aktuelle Koordinate des Objekts wird gelesen. Schritte, die auf eine Bestätigung warten, werden durch diesen Befehl nicht in Routenberechnungen umgewandelt.

Getestetes Fragment C#:
```csharp
case "getx": return new InjectionValue(bridge.GetX(Arg(0, bridge.Self)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 5. GetX

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die aktuelle Koordinate des Objekts wird gelesen. Schritte, die auf eine Bestätigung warten, werden durch diesen Befehl nicht in Routenberechnungen umgewandelt.

Getestetes Fragment C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetX`.

Integer – Koordinate X. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch eine gültige Koordinate. Gemessen in Zellen für Weltobjekte; Dies sind keine Bildschirmpixel.


## Beispiele

### Lesen Sie Ihre Koordinate

```vb
# Lesen Sie Ihre Koordinate
#
# Liest das X-Feld des geladenen Objekts oder des aktuellen Zeichens.
#
# Integer – Koordinate X. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch
# gültige Koordinate. Gemessen in Zellen für Weltobjekte; Dies sind keine Bildschirmpixel.

SUB Main()
    # Das Formular ohne Argument wählt self, das aktuelle Zeichen.
    # position enthält die Koordinate X, nicht serial.

    VAR position = UO.GetX()
    UO.Print('X: ' + STR(position))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Formular ohne Argument wählt self, das aktuelle Zeichen.
- position enthält die Koordinate X, nicht serial.

### Mit ausgewähltem Charakter vergleichen

```vb
# Mit ausgewähltem Charakter vergleichen
#
# Liest das X-Feld des geladenen Objekts oder des aktuellen Zeichens.
#
# Integer – Koordinate X. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch
# gültige Koordinate. Gemessen in Zellen für Weltobjekte; Dies sind keine Bildschirmpixel.

SUB Main()
    # lasttarget sollte auf einen geladenen Charakter oder Gegenstand auf dem Boden zeigen.
    # delta - Differenz entlang einer Achse. Es kommt nicht auf die Länge der Strecke an; Der Wert kann sein
    # negativ.

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetX(other) - UO.GetX()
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
# Liest das X-Feld des geladenen Objekts oder des aktuellen Zeichens.
#
# Integer – Koordinate X. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch
# gültige Koordinate. Gemessen in Zellen für Weltobjekte; Dies sind keine Bildschirmpixel.

SUB Main()
    # id="self" ist eine explizite Form der Zeichenauswahl. WAIT=500 Millisekunden.
    # Der Vergleich zeigt nur die Änderung der X-Achse. Das Verändern einer anderen Achse oder das Drehen hier geht nicht
    # werden berücksichtigt.

    VAR before = UO.GetX('self')
    WAIT(500)
    VAR after = UO.GetX('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- id="self" ist eine explizite Form der Zeichenauswahl. WAIT=500 Millisekunden.
- Der Vergleich zeigt nur die Änderung der X-Achse. Der Wechsel einer anderen Achse oder das Drehen wird hier nicht berücksichtigt.

---

[ru](API-UO-GetX) · [en](API-UO-GetX-en) · [uk](API-UO-GetX-uk) · [de](API-UO-GetX-de) · [fr](API-UO-GetX-fr) · [it](API-UO-GetX-it) · [es](API-UO-GetX-es) · [zh-tw](API-UO-GetX-zh-tw) · [ja](API-UO-GetX-ja) · [ko](API-UO-GetX-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
