# UO.GListClear

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Leert die gesamte temporäre Liste für einen neuen Durchlauf.

## Genaue Syntax

```text
UO.GListClear() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit: kein Rückgabewert; danach ist Size 0.

## Verhalten

- Die Liste gehört zu einer Runtime-Instanz. Getrennte Skriptläufe haben getrennte Listen. Keine Dateispeicherung und kein Bestandteil gespeicherter Profildaten; eine neue Runtime beginnt leer. GList ist von VAR/Dim und UO.SetGlobal getrennt.
- Neue Namen werden angehängt. Ein vorhandener Name ersetzt Wert und Schreibweise an derselben Position. Lesen entfernt nichts. Für stabile Indizes während der Aufzählung weder leeren noch anhängen.
- Lokal, ohne Pakete, Gegenstandssuche oder Wartezeit. Set/Get suchen linear; für große Mengen eignet sich Dictionary. Kein einzelnes Löschen eines Schlüssels in dieser Familie; Clear entfernt alles.

### Interne Funktionen: vom Aufruf zum Ergebnis

Leert die gesamte temporäre Liste für einen neuen Durchlauf.

#### 1. GListClear

GListClear ruft Clear der privaten globalList auf.

Unit: kein Rückgabewert; danach ist Size 0.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GListClear`.

Die Liste gehört zu einer Runtime-Instanz. Getrennte Skriptläufe haben getrennte Listen. Keine Dateispeicherung und kein Bestandteil gespeicherter Profildaten; eine neue Runtime beginnt leer. GList ist von VAR/Dim und UO.SetGlobal getrennt.


## Beispiele

### GListClear — 1

```vb
# GListClear — 1
#
# Leert die gesamte temporäre Liste für einen neuen Durchlauf.
#
# Unit: kein Rückgabewert; danach ist Size 0.

SUB Main()
    # Clear entfernt beide Regeln; Size bestätigt die Leere. Gegenstände bleiben unverändert.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("Batch rules cleared")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Clear entfernt beide Regeln; Size bestätigt die Leere. Gegenstände bleiben unverändert.

### GListClear — 2

```vb
# GListClear — 2
#
# Leert die gesamte temporäre Liste für einen neuen Durchlauf.
#
# Unit: kein Rückgabewert; danach ist Size 0.

SUB Main()
    # Nach dem Leeren wird nur ore mit Grafik 0x19B9 hinzugefügt.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    UO.GListSet("ore", 0x19B9)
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

- Nach dem Leeren wird nur ore mit Grafik 0x19B9 hinzugefügt.

### GListClear — 3

```vb
# GListClear — 3
#
# Leert die gesamte temporäre Liste für einen neuen Durchlauf.
#
# Unit: kein Rückgabewert; danach ist Size 0.

SUB Main()
    # Die kopierte Zahl retained bleibt verfügbar; die Liste enthält danach 0 Einträge.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR retained = UO.GListGet("bandage")
    UO.GListClear()
    UO.Print("Retained graphic: " + CStr(retained))
    UO.Print("Remaining entries: " + CStr(UO.GListSize()))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die kopierte Zahl retained bleibt verfügbar; die Liste enthält danach 0 Einträge.

---

[ru](API-UO-GListClear) · [en](API-UO-GListClear-en) · [uk](API-UO-GListClear-uk) · [de](API-UO-GListClear-de) · [fr](API-UO-GListClear-fr) · [it](API-UO-GListClear-it) · [es](API-UO-GListClear-es) · [zh-tw](API-UO-GListClear-zh-tw) · [ja](API-UO-GListClear-ja) · [ko](API-UO-GListClear-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
