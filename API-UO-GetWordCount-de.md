# UO.GetWordCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Zählt nichtleere Textfelder, um die Anzahl von Koordinaten oder die Grenzen einer Listenschleife zu prüfen.

## Genaue Syntax

```text
UO.GetWordCount(value:String) -> Integer
UO.GetWordCount(value:String, delimiter:String) -> Integer
```

## Parameter

- `value` — Eingabezeichenfolge. Nur dieser Text wird zerlegt; kein selbständiges Lesen von Journal, Datei, Ausrüstung oder Spielwelt.
- `delimiter` — Optionaler Trenner. Ohne Angabe, mit "" oder einem Leerzeichen " " gelten alle Unicode-Leerraumzeichen einschließlich Tabulator und Zeilenumbruch. Andere Trenner sind exakte vollständige Folgen: "::" bedeutet zwei Doppelpunkte hintereinander. Leere Teile werden entfernt, nichtleere Teile nicht getrimmt.

## Rückgabewert

Integer: Anzahl nichtleerer Teile. Leere Eingabe oder nur Trenner ergeben 0. Ein Zähler, kein Boolean: auch 2 ist gültig; count > 0 oder eine genaue Anzahl prüfen.

## Verhalten

- Lokal ohne Pakete oder Spielaktionen. GetWord/UO.GetWord und GetWordCount/UO.GetWordCount nutzen jeweils dieselbe Implementierung. Jeder Aufruf zerlegt den gesamten Text erneut. Anzahl vor Schleifen speichern; große wiederholte Auswertungen besser mit bereits zerlegten Feldern im Array durchführen. Kein CSV-Parser: Anführungszeichen schützen Trenner nicht; leere Spalten gehen verloren.
- [GetWord](API-GetWord-de) · [GetWordCount](API-GetWordCount-de) · [IsNumeric](API-IsNumeric-de)

### Interne Funktionen: vom Aufruf zum Ergebnis

Lokal ohne Pakete oder Spielaktionen. GetWord/UO.GetWord und GetWordCount/UO.GetWordCount nutzen jeweils dieselbe Implementierung. Jeder Aufruf zerlegt den gesamten Text erneut. Anzahl vor Schleifen speichern; große wiederholte Auswertungen besser mit bereits zerlegten Feldern im Array durchführen. Kein CSV-Parser: Anführungszeichen schützen Trenner nicht; leere Spalten gehen verloren.

#### 1. SplitWords

Eingabezeichenfolge. Nur dieser Text wird zerlegt; kein selbständiges Lesen von Journal, Datei, Ausrüstung oder Spielwelt. Optionaler Trenner. Ohne Angabe, mit "" oder einem Leerzeichen " " gelten alle Unicode-Leerraumzeichen einschließlich Tabulator und Zeilenumbruch. Andere Trenner sind exakte vollständige Folgen: "::" bedeutet zwei Doppelpunkte hintereinander. Leere Teile werden entfernt, nichtleere Teile nicht getrimmt.

String[]

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `SplitWords`.

#### 2. GetWordCount

Optionaler Trenner. Ohne Angabe, mit "" oder einem Leerzeichen " " gelten alle Unicode-Leerraumzeichen einschließlich Tabulator und Zeilenumbruch. Andere Trenner sind exakte vollständige Folgen: "::" bedeutet zwei Doppelpunkte hintereinander. Leere Teile werden entfernt, nichtleere Teile nicht getrimmt.

Integer: Anzahl nichtleerer Teile. Leere Eingabe oder nur Trenner ergeben 0. Ein Zähler, kein Boolean: auch 2 ist gültig; count > 0 oder eine genaue Anzahl prüfen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `GetWordCount`.




## Beispiele

### UO.GetWordCount — 1

```vb
# UO.GetWordCount — 1
#
# Zählt nichtleere Textfelder, um die Anzahl von Koordinaten oder die Grenzen einer
# Listenschleife zu prüfen.
#
# Integer: Anzahl nichtleerer Teile. Leere Eingabe oder nur Trenner ergeben 0. Ein Zähler, kein
# Boolean: auch 2 ist gültig; count > 0 oder eine genaue Anzahl prüfen.

SUB Main()
    # HasPoint prüft "1445 1690 0": genau drei numerische Wörter ergeben 1, sonst 0. Nur
    # Formatprüfung, keine Karten-, Koordinatengrenzen- oder Wegprüfung. GetWordCount liefert 3; der
    # Helfer erzeugt das Boolean.
    # HasPoint lehnt zusätzlich NaN und Unendlichkeiten ab, die IsNumeric akzeptieren kann. Endliche
    # Brüche bleiben erlaubt; vor Bewegung ganzzahlige Spielkoordinaten gesondert prüfen.

    RETURN HasPoint("1445 1690 0")
END SUB

SUB HasPoint(text)
    IF UO.GetWordCount(text) <> 3 THEN
        RETURN 0
    END IF
    VAR i = 0
    WHILE i < 3
        IF NOT IsNumeric(UO.GetWord(text, i)) THEN
            RETURN 0
        END IF
        VAR value = CStr(CDbl(UO.GetWord(text, i)))
        IF value = "NaN" OR value = "Infinity" OR value = "-Infinity" THEN
            RETURN 0
        END IF
        i = i + 1
    WEND
    RETURN 1
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- HasPoint prüft "1445 1690 0": genau drei numerische Wörter ergeben 1, sonst 0. Nur Formatprüfung, keine Karten-, Koordinatengrenzen- oder Wegprüfung. GetWordCount liefert 3; der Helfer erzeugt das Boolean.
- HasPoint lehnt zusätzlich NaN und Unendlichkeiten ab, die IsNumeric akzeptieren kann. Endliche Brüche bleiben erlaubt; vor Bewegung ganzzahlige Spielkoordinaten gesondert prüfen.

### UO.GetWordCount — 2

```vb
# UO.GetWordCount — 2
#
# Zählt nichtleere Textfelder, um die Anzahl von Koordinaten oder die Grenzen einer
# Listenschleife zu prüfen.
#
# Integer: Anzahl nichtleerer Teile. Leere Eingabe oder nur Trenner ergeben 0. Ein Zähler, kein
# Boolean: auch 2 ist gültig; count > 0 oder eine genaue Anzahl prüfen.

SUB Main()
    # JoinPriorities zählt die drei nichtleeren Teile von "mage||tank|archer|" einmal, durchläuft
    # 0..2 und liefert "mage > tank > archer". Führende, abschließende und wiederholte | erzeugen
    # keine Prioritäten.

    RETURN JoinPriorities("mage||tank|archer|")
END SUB

SUB JoinPriorities(names)
    VAR count = UO.GetWordCount(names, "|")
    VAR i = 0
    VAR result = ""
    WHILE i < count
        IF i > 0 THEN
            result = result + " > "
        END IF
        result = result + UO.GetWord(names, i, "|")
        i = i + 1
    WEND
    RETURN result
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- JoinPriorities zählt die drei nichtleeren Teile von "mage||tank|archer|" einmal, durchläuft 0..2 und liefert "mage > tank > archer". Führende, abschließende und wiederholte | erzeugen keine Prioritäten.

### UO.GetWordCount — 3

```vb
# UO.GetWordCount — 3
#
# Zählt nichtleere Textfelder, um die Anzahl von Koordinaten oder die Grenzen einer
# Listenschleife zu prüfen.
#
# Integer: Anzahl nichtleerer Teile. Leere Eingabe oder nur Trenner ergeben 0. Ein Zähler, kein
# Boolean: auch 2 ist gültig; count > 0 oder eine genaue Anzahl prüfen.

SUB Main()
    # CountPlaces erhält "Britain::Bank:west::". :: ergibt zwei Felder; das leere Schlussfeld
    # entfällt, Ergebnis 2. Einzelnes : in Bank:west trennt nicht. Ein eigenes Einstellungsformat,
    # keine eingebaute Städteliste.

    RETURN CountPlaces("Britain::Bank:west::")
END SUB

SUB CountPlaces(text)
    RETURN UO.GetWordCount(text, "::")
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- CountPlaces erhält "Britain::Bank:west::". :: ergibt zwei Felder; das leere Schlussfeld entfällt, Ergebnis 2. Einzelnes : in Bank:west trennt nicht. Ein eigenes Einstellungsformat, keine eingebaute Städteliste.

---

[ru](API-UO-GetWordCount) · [en](API-UO-GetWordCount-en) · [uk](API-UO-GetWordCount-uk) · [de](API-UO-GetWordCount-de) · [fr](API-UO-GetWordCount-fr) · [it](API-UO-GetWordCount-it) · [es](API-UO-GetWordCount-es) · [zh-tw](API-UO-GetWordCount-zh-tw) · [ja](API-UO-GetWordCount-ja) · [ko](API-UO-GetWordCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
