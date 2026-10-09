# UO.GListSet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Speichert einen benannten Wert, etwa eine Beuteregel oder einen Zähler, in einer temporären Liste.

## Genaue Syntax

```text
UO.GListSet(nameValue:Any, value:Any) -> Unit
```

## Parameter

- `nameValue` — Any wird in Text umgewandelt. Groß-/Kleinschreibung zählt nicht: bandage und BANDAGE sind derselbe Schlüssel. Ein nichtleerer Name ist empfohlen; leer ist zulässig.
- `value` — Any behält den BASIC-Typ, etwa Integer für Grafik/Zähler oder String für einen Modus. Es wird kein Spielgegenstand erzeugt.

## Rückgabewert

Unit: kein Rückgabewert.

## Verhalten

- Die Liste gehört zu einer Runtime-Instanz. Getrennte Skriptläufe haben getrennte Listen. Keine Dateispeicherung und kein Bestandteil gespeicherter Profildaten; eine neue Runtime beginnt leer. GList ist von VAR/Dim und UO.SetGlobal getrennt.
- Neue Namen werden angehängt. Ein vorhandener Name ersetzt Wert und Schreibweise an derselben Position. Lesen entfernt nichts. Für stabile Indizes während der Aufzählung weder leeren noch anhängen.
- Lokal, ohne Pakete, Gegenstandssuche oder Wartezeit. Set/Get suchen linear; für große Mengen eignet sich Dictionary. Kein einzelnes Löschen eines Schlüssels in dieser Familie; Clear entfernt alles.

### Interne Funktionen: vom Aufruf zum Ergebnis

Speichert einen benannten Wert, etwa eine Beuteregel oder einen Zähler, in einer temporären Liste.

#### 1. GListSet

GListSet: ToString des Namens, FindIndex/OrdinalIgnoreCase, Paar ersetzen oder Add.

Unit: kein Rückgabewert.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GListSet`.

Die Liste gehört zu einer Runtime-Instanz. Getrennte Skriptläufe haben getrennte Listen. Keine Dateispeicherung und kein Bestandteil gespeicherter Profildaten; eine neue Runtime beginnt leer. GList ist von VAR/Dim und UO.SetGlobal getrennt.


## Beispiele

### GListSet — 1

```vb
# GListSet — 1
#
# Speichert einen benannten Wert, etwa eine Beuteregel oder einen Zähler, in einer temporären
# Liste.
#
# Unit: kein Rückgabewert.

SUB Main()
    # bandage/gold sind Regeln mit Grafiknummern. BANDAGE ersetzt die erste ohne dritten Eintrag.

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

- bandage/gold sind Regeln mit Grafiknummern. BANDAGE ersetzt die erste ohne dritten Eintrag.

### GListSet — 2

```vb
# GListSet — 2
#
# Speichert einen benannten Wert, etwa eine Beuteregel oder einen Zähler, in einer temporären
# Liste.
#
# Unit: kein Rückgabewert.

SUB Main()
    # processed steigt in drei Schritten von 0 auf 3; keine Gegenstände werden bewegt.

    UO.GListClear()
    UO.GListSet("processed", 0)
    FOR VAR i = 1 TO 3
        UO.GListSet("processed", UO.GListGet("processed") + 1)
    NEXT
    UO.Print("Recorded count: " + CStr(UO.GListGet("processed")))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- processed steigt in drei Schritten von 0 auf 3; keine Gegenstände werden bewegt.

### GListSet — 3

```vb
# GListSet — 3
#
# Speichert einen benannten Wert, etwa eine Beuteregel oder einen Zähler, in einer temporären
# Liste.
#
# Unit: kein Rückgabewert.

SUB Main()
    # mode ist Text, limit die Zahl 2. Die Bedingung wählt zwei begrenzte Schritte.

    UO.GListClear()
    UO.GListSet("mode", "inspect")
    UO.GListSet("limit", 2)
    IF UO.GListGet("mode") = "inspect" THEN
        FOR VAR i = 1 TO UO.GListGet("limit")
            UO.Print("Inspect batch: " + CStr(i))
        NEXT
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- mode ist Text, limit die Zahl 2. Die Bedingung wählt zwei begrenzte Schritte.

---

[ru](API-UO-GListSet) · [en](API-UO-GListSet-en) · [uk](API-UO-GListSet-uk) · [de](API-UO-GListSet-de) · [fr](API-UO-GListSet-fr) · [it](API-UO-GListSet-it) · [es](API-UO-GListSet-es) · [zh-tw](API-UO-GListSet-zh-tw) · [ja](API-UO-GListSet-ja) · [ko](API-UO-GListSet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
