# UO.GListPosValue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest einen Wert anhand seiner Position, etwa eine gespeicherte Grafiknummer.

## Genaue Syntax

```text
UO.GListPosValue(index:Integer) -> Any
```

## Parameter

- `index` — Integer von 0 bis GListSize()-1; keine Serial, Grafiknummer oder Stapelmenge.

## Rückgabewert

Any: gespeicherter Wert mit Typ; ungültiger Index liefert Integer 0. Auch ein echter Nullwert ist gültig.

## Verhalten

- Die Liste gehört zu einer Runtime-Instanz. Getrennte Skriptläufe haben getrennte Listen. Keine Dateispeicherung und kein Bestandteil gespeicherter Profildaten; eine neue Runtime beginnt leer. GList ist von VAR/Dim und UO.SetGlobal getrennt.
- Neue Namen werden angehängt. Ein vorhandener Name ersetzt Wert und Schreibweise an derselben Position. Lesen entfernt nichts. Für stabile Indizes während der Aufzählung weder leeren noch anhängen.
- Lokal, ohne Pakete, Gegenstandssuche oder Wartezeit. Set/Get suchen linear; für große Mengen eignet sich Dictionary. Kein einzelnes Löschen eines Schlüssels in dieser Familie; Clear entfernt alles.

### Interne Funktionen: vom Aufruf zum Ergebnis

Liest einen Wert anhand seiner Position, etwa eine gespeicherte Grafiknummer.

#### 1. GListPosValue

GListPosValue prüft dieselben Grenzen: Value, sonst InjectionValue.Zero.

Any: gespeicherter Wert mit Typ; ungültiger Index liefert Integer 0. Auch ein echter Nullwert ist gültig.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GListPosValue`.

Die Liste gehört zu einer Runtime-Instanz. Getrennte Skriptläufe haben getrennte Listen. Keine Dateispeicherung und kein Bestandteil gespeicherter Profildaten; eine neue Runtime beginnt leer. GList ist von VAR/Dim und UO.SetGlobal getrennt.


## Beispiele

### GListPosValue — 1

```vb
# GListPosValue — 1
#
# Liest einen Wert anhand seiner Position, etwa eine gespeicherte Grafiknummer.
#
# Any: gespeicherter Wert mit Typ; ungültiger Index liefert Integer 0. Auch ein echter Nullwert
# ist gültig.

SUB Main()
    # Index 1 wählt gold, die zweite Regel; zuerst Grenzen prüfen.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR index = 1
    IF index >= 0 AND index < UO.GListSize() THEN
        VAR graphic = UO.GListPosValue(index)
        UO.Print("Second rule graphic: " + CStr(graphic))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Index 1 wählt gold, die zweite Regel; zuerst Grenzen prüfen.

### GListPosValue — 2

```vb
# GListPosValue — 2
#
# Liest einen Wert anhand seiner Position, etwa eine gespeicherte Grafiknummer.
#
# Any: gespeicherter Wert mit Typ; ungültiger Index liefert Integer 0. Auch ein echter Nullwert
# ist gültig.

SUB Main()
    # Die Schleife sucht in Regeln, nicht in Weltgegenständen; keine Spielanfragen.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR total = UO.GListSize()
    VAR i = 0
    WHILE i < total
        VAR graphic = UO.GListPosValue(i)
        IF graphic = 0x0E21 THEN
            UO.Print("Bandage rule at index " + CStr(i))
        END IF
        i = i + 1
    WEND
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Schleife sucht in Regeln, nicht in Weltgegenständen; keine Spielanfragen.

### GListPosValue — 3

```vb
# GListPosValue — 3
#
# Liest einen Wert anhand seiner Position, etwa eine gespeicherte Grafiknummer.
#
# Any: gespeicherter Wert mit Typ; ungültiger Index liefert Integer 0. Auch ein echter Nullwert
# ist gültig.

SUB Main()
    # Index 0 existiert, deshalb ist Null ein gültiger Zähler und kein Abwesenheitsnachweis.

    UO.GListClear()
    UO.GListSet("processed", 0)
    VAR index = 0
    IF index < UO.GListSize() THEN
        VAR count = UO.GListPosValue(index)
        UO.Print("Valid zero count: " + CStr(count))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Index 0 existiert, deshalb ist Null ein gültiger Zähler und kein Abwesenheitsnachweis.

---

[ru](API-UO-GListPosValue) · [en](API-UO-GListPosValue-en) · [uk](API-UO-GListPosValue-uk) · [de](API-UO-GListPosValue-de) · [fr](API-UO-GListPosValue-fr) · [it](API-UO-GListPosValue-it) · [es](API-UO-GListPosValue-es) · [zh-tw](API-UO-GListPosValue-zh-tw) · [ja](API-UO-GListPosValue-ja) · [ko](API-UO-GListPosValue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
