# UO.GListPosName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest einen Eintragsnamen anhand seiner Position.

## Genaue Syntax

```text
UO.GListPosName(index:Integer) -> String
```

## Parameter

- `index` — Integer von 0 bis GListSize()-1; keine Serial, Grafiknummer oder Stapelmenge.

## Rückgabewert

String: zuletzt gespeicherte Namensschreibweise. Ungültiger Index oder leerer Schlüssel liefern "".

## Verhalten

- Die Liste gehört zu einer Runtime-Instanz. Getrennte Skriptläufe haben getrennte Listen. Keine Dateispeicherung und kein Bestandteil gespeicherter Profildaten; eine neue Runtime beginnt leer. GList ist von VAR/Dim und UO.SetGlobal getrennt.
- Neue Namen werden angehängt. Ein vorhandener Name ersetzt Wert und Schreibweise an derselben Position. Lesen entfernt nichts. Für stabile Indizes während der Aufzählung weder leeren noch anhängen.
- Lokal, ohne Pakete, Gegenstandssuche oder Wartezeit. Set/Get suchen linear; für große Mengen eignet sich Dictionary. Kein einzelnes Löschen eines Schlüssels in dieser Familie; Clear entfernt alles.

### Interne Funktionen: vom Aufruf zum Ergebnis

Liest einen Eintragsnamen anhand seiner Position.

#### 1. GListPosName

GListPosName prüft 0 <= index < Count: Key, sonst String.Empty.

String: zuletzt gespeicherte Namensschreibweise. Ungültiger Index oder leerer Schlüssel liefern "".

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GListPosName`.

Die Liste gehört zu einer Runtime-Instanz. Getrennte Skriptläufe haben getrennte Listen. Keine Dateispeicherung und kein Bestandteil gespeicherter Profildaten; eine neue Runtime beginnt leer. GList ist von VAR/Dim und UO.SetGlobal getrennt.


## Beispiele

### GListPosName — 1

```vb
# GListPosName — 1
#
# Liest einen Eintragsnamen anhand seiner Position.
#
# String: zuletzt gespeicherte Namensschreibweise. Ungültiger Index oder leerer Schlüssel
# liefern "".

SUB Main()
    # Index 0 ist die erste Regel; zuerst wird auf eine nichtleere Liste geprüft.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    IF UO.GListSize() > 0 THEN
        VAR first = UO.GListPosName(0)
        UO.Print("First rule: " + first)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Index 0 ist die erste Regel; zuerst wird auf eine nichtleere Liste geprüft.

### GListPosName — 2

```vb
# GListPosName — 2
#
# Liest einen Eintragsnamen anhand seiner Position.
#
# String: zuletzt gespeicherte Namensschreibweise. Ungültiger Index oder leerer Schlüssel
# liefern "".

SUB Main()
    # HasEntry liefert TRUE für den gespeicherten Nullzähler und FALSE für den fehlenden Namen.

    UO.GListClear()
    UO.GListSet("processed", 0)
    IF HasEntry("processed") THEN
        VAR count = UO.GListGet("processed")
        UO.Print("Recorded count: " + CStr(count))
    END IF
    IF NOT HasEntry("missing") THEN
        UO.Print("No entry named missing")
    END IF
END SUB

FUNCTION HasEntry(name)
    VAR i = 0
    WHILE i < UO.GListSize()
        IF UCase(UO.GListPosName(i)) = UCase(name) THEN
            RETURN TRUE
        END IF
        i = i + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- HasEntry liefert TRUE für den gespeicherten Nullzähler und FALSE für den fehlenden Namen.

### GListPosName — 3

```vb
# GListPosName — 3
#
# Liest einen Eintragsnamen anhand seiner Position.
#
# String: zuletzt gespeicherte Namensschreibweise. Ungültiger Index oder leerer Schlüssel
# liefern "".

SUB Main()
    # Die erste Schreibweise wird BANDAGE; gold bleibt an zweiter Stelle.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListSet("BANDAGE", 0x0E21)
    VAR i = 0
    WHILE i < UO.GListSize()
        VAR name = UO.GListPosName(i)
        VAR graphic = UO.GListPosValue(i)
        UO.Print(name + " | graphic: " + CStr(graphic))
        i = i + 1
    WEND
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die erste Schreibweise wird BANDAGE; gold bleibt an zweiter Stelle.

---

[ru](API-UO-GListPosName) · [en](API-UO-GListPosName-en) · [uk](API-UO-GListPosName-uk) · [de](API-UO-GListPosName-de) · [fr](API-UO-GListPosName-fr) · [it](API-UO-GListPosName-it) · [es](API-UO-GListPosName-es) · [zh-tw](API-UO-GListPosName-zh-tw) · [ja](API-UO-GListPosName-ja) · [ko](API-UO-GListPosName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
