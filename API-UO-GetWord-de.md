# UO.GetWord

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest ein Wort oder Feld aus Text, etwa Koordinaten, Prioritäten oder gespeicherte Skripteinstellungen.

## Genaue Syntax

```text
UO.GetWord(value:String, wordIndex:Integer) -> String
UO.GetWord(value:String, wordIndex:Integer, delimiter:String) -> String
```

## Parameter

- `value` — Eingabezeichenfolge. Nur dieser Text wird zerlegt; kein selbständiges Lesen von Journal, Datei, Ausrüstung oder Spielwelt.
- `wordIndex` — Ganzzahliger Wortindex ab 0: 0 ist das erste, 1 das zweite Wort. Negative Indizes oder Indizes ab der Wortanzahl liefern eine leere Zeichenfolge.
- `delimiter` — Optionaler Trenner. Ohne Angabe, mit "" oder einem Leerzeichen " " gelten alle Unicode-Leerraumzeichen einschließlich Tabulator und Zeilenumbruch. Andere Trenner sind exakte vollständige Folgen: "::" bedeutet zwei Doppelpunkte hintereinander. Leere Teile werden entfernt, nichtleere Teile nicht getrimmt.

## Rückgabewert

String: gewählter nichtleerer Teil oder "" bei fehlendem Index. Text, keine ID, kein type und keine Zahl; Zahlen erst mit IsNumeric prüfen und gesondert umwandeln.

## Verhalten

- Lokal ohne Pakete oder Spielaktionen. GetWord/UO.GetWord und GetWordCount/UO.GetWordCount nutzen jeweils dieselbe Implementierung. Jeder Aufruf zerlegt den gesamten Text erneut. Anzahl vor Schleifen speichern; große wiederholte Auswertungen besser mit bereits zerlegten Feldern im Array durchführen. Kein CSV-Parser: Anführungszeichen schützen Trenner nicht; leere Spalten gehen verloren.
- [GetWord](API-GetWord-de) · [GetWordCount](API-GetWordCount-de) · [IsNumeric](API-IsNumeric-de)

### Interne Funktionen: vom Aufruf zum Ergebnis

Lokal ohne Pakete oder Spielaktionen. GetWord/UO.GetWord und GetWordCount/UO.GetWordCount nutzen jeweils dieselbe Implementierung. Jeder Aufruf zerlegt den gesamten Text erneut. Anzahl vor Schleifen speichern; große wiederholte Auswertungen besser mit bereits zerlegten Feldern im Array durchführen. Kein CSV-Parser: Anführungszeichen schützen Trenner nicht; leere Spalten gehen verloren.

#### 1. SplitWords

Eingabezeichenfolge. Nur dieser Text wird zerlegt; kein selbständiges Lesen von Journal, Datei, Ausrüstung oder Spielwelt. Optionaler Trenner. Ohne Angabe, mit "" oder einem Leerzeichen " " gelten alle Unicode-Leerraumzeichen einschließlich Tabulator und Zeilenumbruch. Andere Trenner sind exakte vollständige Folgen: "::" bedeutet zwei Doppelpunkte hintereinander. Leere Teile werden entfernt, nichtleere Teile nicht getrimmt.

String[]

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `SplitWords`.

#### 2. GetWord

Ganzzahliger Wortindex ab 0: 0 ist das erste, 1 das zweite Wort. Negative Indizes oder Indizes ab der Wortanzahl liefern eine leere Zeichenfolge.

String: gewählter nichtleerer Teil oder "" bei fehlendem Index. Text, keine ID, kein type und keine Zahl; Zahlen erst mit IsNumeric prüfen und gesondert umwandeln.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `GetWord`.




## Beispiele

### UO.GetWord — 1

```vb
# UO.GetWord — 1
#
# Liest ein Wort oder Feld aus Text, etwa Koordinaten, Prioritäten oder gespeicherte
# Skripteinstellungen.
#
# String: gewählter nichtleerer Teil oder "" bei fehlendem Index. Text, keine ID, kein type und
# keine Zahl; Zahlen erst mit IsNumeric prüfen und gesondert umwandeln.

SUB Main()
    # ReadX erhält "move   1445 1690", prüft drei Wörter und move. Index 1 wählt X; IsNumeric prüft
    # den Text, CInt liefert 1445. Nur Auswertung einer Einstellung, keine Bewegung. Ungültige
    # Eingaben liefern -1.
    # ReadX verlangt vor CInt ein ganzzahliges X in 0..65535; NaN, Unendlichkeit und Bruchteile
    # werden abgelehnt. Y wird hier nicht geprüft.

    RETURN ReadX("move   1445 1690")
END SUB

SUB ReadX(text)
    IF UO.GetWordCount(text) <> 3 THEN
        RETURN -1
    END IF
    IF UO.GetWord(text, 0) <> "move" THEN
        RETURN -1
    END IF
    VAR xText = UO.GetWord(text, 1)
    IF NOT IsNumeric(xText) THEN
        RETURN -1
    END IF
    VAR x = CDbl(xText)
    IF CStr(x) = "NaN" OR x < 0 OR x > 65535 THEN
        RETURN -1
    END IF
    IF x <> Fix(x) THEN
        RETURN -1
    END IF
    RETURN CInt(x)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ReadX erhält "move   1445 1690", prüft drei Wörter und move. Index 1 wählt X; IsNumeric prüft den Text, CInt liefert 1445. Nur Auswertung einer Einstellung, keine Bewegung. Ungültige Eingaben liefern -1.
- ReadX verlangt vor CInt ein ganzzahliges X in 0..65535; NaN, Unendlichkeit und Bruchteile werden abgelehnt. Y wird hier nicht geprüft.

### UO.GetWord — 2

```vb
# UO.GetWord — 2
#
# Liest ein Wort oder Feld aus Text, etwa Koordinaten, Prioritäten oder gespeicherte
# Skripteinstellungen.
#
# String: gewählter nichtleerer Teil oder "" bei fehlendem Index. Text, keine ID, kein type und
# keine Zahl; Zahlen erst mit IsNumeric prüfen und gesondert umwandeln.

SUB Main()
    # PriorityAt erhält "mage||tank|archer|" und index=1. | entfernt leere Teile; Ergebnis tank.
    # Namen sind frei wählbar, ohne ClassMask-Registrierung oder Ausrüstungsprüfung. Beim Zählen und
    # Auswählen dieselben Trennregeln verwenden.

    RETURN PriorityAt("mage||tank|archer|", 1)
END SUB

SUB PriorityAt(names, index)
    RETURN UO.GetWord(names, index, "|")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- PriorityAt erhält "mage||tank|archer|" und index=1. | entfernt leere Teile; Ergebnis tank. Namen sind frei wählbar, ohne ClassMask-Registrierung oder Ausrüstungsprüfung. Beim Zählen und Auswählen dieselben Trennregeln verwenden.

### UO.GetWord — 3

```vb
# UO.GetWord — 3
#
# Liest ein Wort oder Feld aus Text, etwa Koordinaten, Prioritäten oder gespeicherte
# Skripteinstellungen.
#
# String: gewählter nichtleerer Teil oder "" bei fehlendem Index. Text, keine ID, kein type und
# keine Zahl; Zahlen erst mit IsNumeric prüfen und gesondert umwandeln.

SUB Main()
    # ReadPlace zerlegt "Britain::Bank:west" mit ::. Index 1 liefert Bank:west, der einzelne
    # Doppelpunkt bleibt. Bei nicht genau zwei nichtleeren Teilen liefert der Helfer "". Umgebende
    # Leerzeichen bleiben erhalten.

    RETURN ReadPlace("Britain::Bank:west")
END SUB

SUB ReadPlace(text)
    IF UO.GetWordCount(text, "::") <> 2 THEN
        RETURN ""
    END IF
    RETURN UO.GetWord(text, 1, "::")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ReadPlace zerlegt "Britain::Bank:west" mit ::. Index 1 liefert Bank:west, der einzelne Doppelpunkt bleibt. Bei nicht genau zwei nichtleeren Teilen liefert der Helfer "". Umgebende Leerzeichen bleiben erhalten.

---

[ru](API-UO-GetWord) · [en](API-UO-GetWord-en) · [uk](API-UO-GetWord-uk) · [de](API-UO-GetWord-de) · [fr](API-UO-GetWord-fr) · [it](API-UO-GetWord-it) · [es](API-UO-GetWord-es) · [zh-tw](API-UO-GetWord-zh-tw) · [ja](API-UO-GetWord-ja) · [ko](API-UO-GetWord-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
