# UO.GListGet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest eine temporäre Regel oder einen Zähler anhand des Namens.

## Genaue Syntax

```text
UO.GListGet(nameValue:Any) -> Any
```

## Parameter

- `nameValue` — Any wird in Text umgewandelt. Groß-/Kleinschreibung zählt nicht: bandage und BANDAGE sind derselbe Schlüssel. Ein nichtleerer Name ist empfohlen; leer ist zulässig.

## Rückgabewert

Any: gespeicherter Wert mit Typ. Ein fehlender Schlüssel liefert Integer 0 und ist dadurch allein nicht von gespeichertem Null zu unterscheiden.

## Verhalten

- Die Liste gehört zu einer Runtime-Instanz. Getrennte Skriptläufe haben getrennte Listen. Keine Dateispeicherung und kein Bestandteil gespeicherter Profildaten; eine neue Runtime beginnt leer. GList ist von VAR/Dim und UO.SetGlobal getrennt.
- Neue Namen werden angehängt. Ein vorhandener Name ersetzt Wert und Schreibweise an derselben Position. Lesen entfernt nichts. Für stabile Indizes während der Aufzählung weder leeren noch anhängen.
- Lokal, ohne Pakete, Gegenstandssuche oder Wartezeit. Set/Get suchen linear; für große Mengen eignet sich Dictionary. Kein einzelnes Löschen eines Schlüssels in dieser Familie; Clear entfernt alles.

### Interne Funktionen: vom Aufruf zum Ergebnis

Liest eine temporäre Regel oder einen Zähler anhand des Namens.

#### 1. GListGet

GListGet: Namenssuche, dann Value oder InjectionValue.Zero.

Any: gespeicherter Wert mit Typ. Ein fehlender Schlüssel liefert Integer 0 und ist dadurch allein nicht von gespeichertem Null zu unterscheiden.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GListGet`.

Die Liste gehört zu einer Runtime-Instanz. Getrennte Skriptläufe haben getrennte Listen. Keine Dateispeicherung und kein Bestandteil gespeicherter Profildaten; eine neue Runtime beginnt leer. GList ist von VAR/Dim und UO.SetGlobal getrennt.


## Beispiele

### GListGet — 1

```vb
# GListGet — 1
#
# Liest eine temporäre Regel oder einen Zähler anhand des Namens.
#
# Any: gespeicherter Wert mit Typ. Ein fehlender Schlüssel liefert Integer 0 und ist dadurch
# allein nicht von gespeichertem Null zu unterscheiden.

SUB Main()
    # BANDAGE findet bandage. 0x0E21 ist die Verbandgrafik, keine Serial.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR graphic = UO.GListGet("BANDAGE")
    IF graphic = 0x0E21 THEN
        UO.Print("Bandage rule selected")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- BANDAGE findet bandage. 0x0E21 ist die Verbandgrafik, keine Serial.

### GListGet — 2

```vb
# GListGet — 2
#
# Liest eine temporäre Regel oder einen Zähler anhand des Namens.
#
# Any: gespeicherter Wert mit Typ. Ein fehlender Schlüssel liefert Integer 0 und ist dadurch
# allein nicht von gespeichertem Null zu unterscheiden.

SUB Main()
    # Die vollständige HasEntry-Funktion unterscheidet anhand der ASCII-Namen gespeichertes Null und
    # fehlende Schlüssel.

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

- Die vollständige HasEntry-Funktion unterscheidet anhand der ASCII-Namen gespeichertes Null und fehlende Schlüssel.

### GListGet — 3

```vb
# GListGet — 3
#
# Liest eine temporäre Regel oder einen Zähler anhand des Namens.
#
# Any: gespeicherter Wert mit Typ. Ein fehlender Schlüssel liefert Integer 0 und ist dadurch
# allein nicht von gespeichertem Null zu unterscheiden.

SUB Main()
    # delay ist in Millisekunden. Der Bereich 50–5000 erlaubt hier WAIT(350).

    UO.GListClear()
    UO.GListSet("delay", 350)
    VAR delayMs = UO.GListGet("delay")
    IF delayMs >= 50 AND delayMs <= 5000 THEN
        WAIT(delayMs)
    ELSE
        UO.Print("Delay outside the accepted range")
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- delay ist in Millisekunden. Der Bereich 50–5000 erlaubt hier WAIT(350).

---

[ru](API-UO-GListGet) · [en](API-UO-GListGet-en) · [uk](API-UO-GListGet-uk) · [de](API-UO-GListGet-de) · [fr](API-UO-GListGet-fr) · [it](API-UO-GListGet-it) · [es](API-UO-GListGet-es) · [zh-tw](API-UO-GListGet-zh-tw) · [ja](API-UO-GListGet-ja) · [ko](API-UO-GListGet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
