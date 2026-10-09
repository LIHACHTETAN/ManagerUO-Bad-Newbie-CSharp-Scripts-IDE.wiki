# UO.GListSize

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Zählt Einträge zur Leerprüfung oder begrenzten Aufzählung.

## Genaue Syntax

```text
UO.GListSize() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer >= 0: Anzahl eindeutiger Namen, nicht Gegenstände oder Stapeleinheiten.

## Verhalten

- Die Liste gehört zu einer Runtime-Instanz. Getrennte Skriptläufe haben getrennte Listen. Keine Dateispeicherung und kein Bestandteil gespeicherter Profildaten; eine neue Runtime beginnt leer. GList ist von VAR/Dim und UO.SetGlobal getrennt.
- Neue Namen werden angehängt. Ein vorhandener Name ersetzt Wert und Schreibweise an derselben Position. Lesen entfernt nichts. Für stabile Indizes während der Aufzählung weder leeren noch anhängen.
- Lokal, ohne Pakete, Gegenstandssuche oder Wartezeit. Set/Get suchen linear; für große Mengen eignet sich Dictionary. Kein einzelnes Löschen eines Schlüssels in dieser Familie; Clear entfernt alles.

### Interne Funktionen: vom Aufruf zum Ergebnis

Zählt Einträge zur Leerprüfung oder begrenzten Aufzählung.

#### 1. GListSize

GListSize liest Count der privaten globalList.

Integer >= 0: Anzahl eindeutiger Namen, nicht Gegenstände oder Stapeleinheiten.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GListSize`.

Die Liste gehört zu einer Runtime-Instanz. Getrennte Skriptläufe haben getrennte Listen. Keine Dateispeicherung und kein Bestandteil gespeicherter Profildaten; eine neue Runtime beginnt leer. GList ist von VAR/Dim und UO.SetGlobal getrennt.


## Beispiele

### GListSize — 1

```vb
# GListSize — 1
#
# Zählt Einträge zur Leerprüfung oder begrenzten Aufzählung.
#
# Integer >= 0: Anzahl eindeutiger Namen, nicht Gegenstände oder Stapeleinheiten.

SUB Main()
    # Eine leere Liste beendet die Prozedur vor der Verarbeitung.

    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("No batch rules; stop here")
        RETURN
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Eine leere Liste beendet die Prozedur vor der Verarbeitung.

### GListSize — 2

```vb
# GListSize — 2
#
# Zählt Einträge zur Leerprüfung oder begrenzten Aufzählung.
#
# Integer >= 0: Anzahl eindeutiger Namen, nicht Gegenstände oder Stapeleinheiten.

SUB Main()
    # Gültig sind 0 und 1; i < Size verhindert Index 2.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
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

- Gültig sind 0 und 1; i < Size verhindert Index 2.

### GListSize — 3

```vb
# GListSize — 3
#
# Zählt Einträge zur Leerprüfung oder begrenzten Aufzählung.
#
# Integer >= 0: Anzahl eindeutiger Namen, nicht Gegenstände oder Stapeleinheiten.

SUB Main()
    # BANDAGE ersetzen lässt Size bei 2.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR before = UO.GListSize()
    UO.GListSet("BANDAGE", 0x0E21)
    IF UO.GListSize() = before THEN
        UO.Print("Existing rule updated without an extra entry")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- BANDAGE ersetzen lässt Size bei 2.

---

[ru](API-UO-GListSize) · [en](API-UO-GListSize-en) · [uk](API-UO-GListSize-uk) · [de](API-UO-GListSize-de) · [fr](API-UO-GListSize-fr) · [it](API-UO-GListSize-it) · [es](API-UO-GListSize-es) · [zh-tw](API-UO-GListSize-zh-tw) · [ja](API-UO-GListSize-ja) · [ko](API-UO-GListSize-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
