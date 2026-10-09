# UO.Picking

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft, ob der Cursor des Kunden mit einem abgeholten Artikel belegt ist.

## Genaue Syntax

```text
UO.Picking() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer 1 – ItemHold.Enabled installiert; 0 – nicht installiert. Dies ist ein Clientstatus, keine ID- oder Serverzustellungsbestätigung. Ein von einer Maus oder einem anderen Skript aufgenommenes Objekt wird berücksichtigt.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Beim Lesen wird kein Gegenstand hochgehoben oder fallen gelassen.
- Überprüfen Sie für Ihre eigene Überweisung auch das Ergebnis Drag/DragItem; Der beschäftigte Cursor einer anderen Person bedeutet nicht, dass das gewünschte Element erfolgreich übernommen wurde.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. Picking

Überprüft, ob der Cursor des Kunden mit einem abgeholten Artikel belegt ist.

Eingetragene Formulare:
```text
UO.Picking() -> Integer
```

Beim Lesen wird kein Gegenstand hochgehoben oder fallen gelassen.

Getestetes Fragment C#:
```csharp
public int Picking() => bridge.Picking();
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Picking`.

#### 2. Picking

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Überprüfen Sie für Ihre eigene Überweisung auch das Ergebnis Drag/DragItem; Der beschäftigte Cursor einer anderen Person bedeutet nicht, dass das gewünschte Element erfolgreich übernommen wurde.

Getestetes Fragment C#:
```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Picking`.

Integer 1 – ItemHold.Enabled installiert; 0 – nicht installiert. Dies ist ein Clientstatus, keine ID- oder Serverzustellungsbestätigung. Ein von einer Maus oder einem anderen Skript aufgenommenes Objekt wird berücksichtigt.


## Beispiele

### Status anzeigen

```vb
# Status anzeigen
#
# Überprüft, ob der Cursor des Kunden mit einem abgeholten Artikel belegt ist.
#
# Integer 1 – ItemHold.Enabled installiert; 0 – nicht installiert. Dies ist der Status des Clients, nicht ID und nicht
# Bestätigung der Serverzustellung. Ein von einer Maus oder einem anderen Skript aufgenommenes Objekt wird berücksichtigt.

SUB Main()
    # Es gibt keine Argumente.
    # Ausgänge 1 oder 0.

    UO.Print(STR(UO.Picking()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente.
- Ausgänge 1 oder 0.

### Überprüfen Sie vor dem Greifen die besetzten Hände

```vb
# Überprüfen Sie vor dem Greifen die besetzten Hände
#
# Überprüft, ob der Cursor des Kunden mit einem abgeholten Artikel belegt ist.
#
# Integer 1 – ItemHold.Enabled installiert; 0 – nicht installiert. Dies ist der Status des Clients, nicht ID und nicht
# Bestätigung der Serverzustellung. Ein von einer Maus oder einem anderen Skript aufgenommenes Objekt wird berücksichtigt.

SUB Main()
    # Ein Argument Drag bedeutet den gesamten Stapel und timeout=0.
    # Picking überprüft den freigegebenen Cursor des Clients. Führen Sie nicht zwei unabhängige Migrationen gleichzeitig durch.

    IF UO.Picking() = 0 THEN
        IF UO.Drag('loot') THEN
            VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein Argument Drag bedeutet den gesamten Stapel und timeout=0.
- Picking überprüft den freigegebenen Cursor des Clients. Führen Sie nicht zwei unabhängige Migrationen gleichzeitig durch.

### Warten Sie, bis der Cursor mit Limit frei ist

```vb
# Warten Sie, bis der Cursor mit Limit frei ist
#
# Überprüft, ob der Cursor des Kunden mit einem abgeholten Artikel belegt ist.
#
# Integer 1 – ItemHold.Enabled installiert; 0 – nicht installiert. Dies ist der Status des Clients, nicht ID und nicht
# Bestätigung der Serverzustellung. Ein von einer Maus oder einem anderen Skript aufgenommenes Objekt wird berücksichtigt.

SUB Main()
    # Die Prüfung wird bis zu zwanzig Mal mit Pausen von 50 ms wiederholt.
    # Der Befehl lässt den Cursor nicht los und bricht die Bewegung einer anderen Person nicht ab.

    VAR tries = 0
    WHILE UO.Picking() AND tries < 20
        WAIT(50)
        tries = tries + 1
    WEND
    IF UO.Picking() THEN
        UO.Print('Cursor is still occupied')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Prüfung wird bis zu zwanzig Mal mit Pausen von 50 ms wiederholt.
- Der Befehl lässt den Cursor nicht los und bricht die Bewegung einer anderen Person nicht ab.

---

[ru](API-UO-Picking) · [en](API-UO-Picking-en) · [uk](API-UO-Picking-uk) · [de](API-UO-Picking-de) · [fr](API-UO-Picking-fr) · [it](API-UO-Picking-it) · [es](API-UO-Picking-es) · [zh-tw](API-UO-Picking-zh-tw) · [ja](API-UO-Picking-ja) · [ko](API-UO-Picking-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
