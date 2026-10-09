# UO.IsMovable

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft lokale Anzeichen der Portabilität eines bekannten Artikels gemäß den Auswahlregeln Classic UO.

## Genaue Syntax

```text
UO.IsMovable(ObjID:Any) -> Integer
```

## Parameter

- `ObjID` — Obligatorisches serial/ID eines bestimmten Objekts: Integer, hex-Zeichenfolge oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird in 0 aufgelöst; Der Befehl öffnet kein neues target.

## Rückgabewert

Integer 1 – Der Gegenstand wurde nicht entfernt, ist nicht multi und wird nicht durch die lokale Gewichts-/Movable-Regel für Gegenstände am Boden blockiert. Integer 0 – mobile, multi, unbekannter/entfernter Gegenstand oder blockierter Gegenstand am Boden. 1 garantiert keinen Erfolg. Drag/MoveItem: Bereich, Zugriff, Cursorstatus und endgültige Serverentscheidung werden separat geprüft.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Am Boden gilt ein Gegenstand als gesperrt, wenn sein Rekordgewicht tiledata größer als 90 ist und das Server-Flag Movable fehlt. Für das Gewicht 90 und kleiner ist dieses Flag nicht erforderlich.
- Innerhalb eines Containers gilt die Regel, einen Gegenstand auf dem Boden zu blockieren, nicht. Das Gewicht von tiledata ist hier ein Dienstattribut und nicht GetQuantity und nicht das aktuelle Gewicht des Zeichens.
- Andere Kundendokumentationen können abweichende Gewichtsbeschreibungen enthalten. Die eigentliche Regel GameActions.PickUp dieses Clients wird hier beschrieben.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Überprüft lokale Anzeichen der Portabilität eines bekannten Artikels gemäß den Auswahlregeln Classic UO.

Eingetragene Formulare:
```text
UO.IsMovable(ObjID:Any) -> Integer
```

Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.

Getestetes Fragment C#:
```csharp
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. IsMovable

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das Ergebnis bezieht sich auf den Moment des Lesens. Nach WAIT oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

Getestetes Fragment C#:
```csharp
public int IsMovable(int id) => Invoke(() =>
            _world.Items.Get(unchecked((uint)id)) is Item item
            && !item.IsDestroyed && !item.IsMulti
            && (!item.OnGround || !item.IsLocked) ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsMovable`.

Integer 1 – Der Gegenstand wurde nicht entfernt, ist nicht multi und wird nicht durch die lokale Gewichts-/Movable-Regel für Gegenstände am Boden blockiert. Integer 0 – mobile, multi, unbekannter/entfernter Gegenstand oder blockierter Gegenstand am Boden. 1 garantiert keinen Erfolg. Drag/MoveItem: Bereich, Zugriff, Cursorstatus und endgültige Serverentscheidung werden separat geprüft.


## Beispiele

### Überprüfen Sie das letzte Element, ohne es zu verschieben

```vb
# Überprüfen Sie das letzte Element, ohne es zu verschieben
#
# Überprüft lokale Anzeichen der Portabilität eines bekannten Artikels gemäß den Auswahlregeln Classic UO.
#
# Integer 1 – das Element wird nicht gelöscht, nicht multi und nicht durch die lokale Gewichtsregel/Movable blockiert
# Gegenstände auf dem Boden. Integer 0 - mobile, multi, unbekannter/entfernter Artikel oder
# blockiertes Objekt auf dem Boden. 1 garantiert keinen Erfolg. Drag/MoveItem: Reichweite, Zugriff,
# Der Cursorstatus und die endgültige Entscheidung des Servers werden separat überprüft.

SUB Main()
    # item - serial des zuletzt verwendeten Artikels. Die Zahl movable ist nicht ihre Menge.
    # Das Beispiel holt nichts ab und sendet nichts an den Server.

    VAR item = UO.GetSerial('lastobject')
    VAR movable = UO.IsMovable(item)
    UO.Print('Locally movable 1/0: ' + STR(movable))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- item - serial des zuletzt verwendeten Artikels. Die Zahl movable ist nicht ihre Menge.
- Das Beispiel holt nichts ab und sendet nichts an den Server.

### Schätzen Sie Vorzeichen und Entfernung separat ab

```vb
# Schätzen Sie Vorzeichen und Entfernung separat ab
#
# Überprüft lokale Anzeichen der Portabilität eines bekannten Artikels gemäß den Auswahlregeln Classic UO.
#
# Integer 1 – das Element wird nicht gelöscht, nicht multi und nicht durch die lokale Gewichtsregel/Movable blockiert
# Gegenstände auf dem Boden. Integer 0 - mobile, multi, unbekannter/entfernter Artikel oder
# blockiertes Objekt auf dem Boden. 1 garantiert keinen Erfolg. Drag/MoveItem: Reichweite, Zugriff,
# Der Cursorstatus und die endgültige Entscheidung des Servers werden separat überprüft.

SUB Main()
    # Für einen Gegenstand am Boden zeigt GetDistance die bekannte Reichweite des Kunden an.
    # Selbst mit movable=1 ist das Objekt möglicherweise zu weit entfernt. Ein positives Ergebnis gibt es nicht
    # Serverberechtigung zur Übertragung.

    VAR item = UO.GetSerial('lasttarget')
    IF UO.Exists(item) THEN
        VAR movable = UO.IsMovable(item)
        VAR distance = UO.GetDistance(item)
        UO.Print('Movable: ' + STR(movable))
        UO.Print('Distance: ' + STR(distance))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Für einen Gegenstand am Boden zeigt GetDistance die bekannte Reichweite des Kunden an.
- Selbst mit movable=1 ist das Objekt möglicherweise zu weit entfernt. Ein positives Ergebnis bedeutet nicht, dass der Server die Erlaubnis zur Übertragung erteilt hat.

### Überprüfen Sie den gesamten gefundenen Stapel

```vb
# Überprüfen Sie den gesamten gefundenen Stapel
#
# Überprüft lokale Anzeichen der Portabilität eines bekannten Artikels gemäß den Auswahlregeln Classic UO.
#
# Integer 1 – das Element wird nicht gelöscht, nicht multi und nicht durch die lokale Gewichtsregel/Movable blockiert
# Gegenstände auf dem Boden. Integer 0 - mobile, multi, unbekannter/entfernter Artikel oder
# blockiertes Objekt auf dem Boden. 1 garantiert keinen Erfolg. Drag/MoveItem: Reichweite, Zugriff,
# Der Cursorstatus und die endgültige Entscheidung des Servers werden separat überprüft.

SUB Main()
    # FindType wählt ein serial-Gold einer beliebigen Farbe im Rucksack aus.
    # IsMovable prüft den gesamten Artikel. GetQuantity liest separat die Anzahl der Einsen; Ergebnis
    # IsMovable ersetzt diesen Zähler nicht.

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        IF UO.IsMovable(item) THEN
            VAR units = UO.GetQuantity(item)
            UO.Print('Selected stack units: ' + STR(units))
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- FindType wählt ein serial-Gold einer beliebigen Farbe im Rucksack aus.
- IsMovable prüft den gesamten Artikel. GetQuantity liest separat die Anzahl der Einsen; Das Ergebnis IsMovable ersetzt diesen Zähler nicht.

---

[ru](API-UO-IsMovable) · [en](API-UO-IsMovable-en) · [uk](API-UO-IsMovable-uk) · [de](API-UO-IsMovable-de) · [fr](API-UO-IsMovable-fr) · [it](API-UO-IsMovable-it) · [es](API-UO-IsMovable-es) · [zh-tw](API-UO-IsMovable-zh-tw) · [ja](API-UO-IsMovable-ja) · [ko](API-UO-IsMovable-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
