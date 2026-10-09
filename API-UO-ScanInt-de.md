# UO.ScanInt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sucht die erste vorzeichenbehaftete decimal/hex-Nummer in der Zeichenfolge, beginnend an der Position.

## Genaue Syntax

```text
UO.ScanInt(textValue:Any, startValue:Any) -> Integer
```

## Parameter

- `textValue` — Text über ToString. Sucht nach der ersten Übereinstimmung des regulären Ausdrucks [-+]?(?:0[xX][0-9A-Fa-f]+|\d+).
- `startValue` — Integer, Nullposition UTF-16. Beschränkt auf 0..text.Length; kein Index von 1.

## Rückgabewert

Integer ist die erste erkannte 32-Bit-Nummer. Es gibt keine Übereinstimmung oder die Nummer passt nicht - 0; eine echte Null ergibt auch 0.

## Verhalten

- Regex.Match gilt für Substring(start). Wenn beim ersten Treffer TryStr2Int nicht konvertiert werden kann, werden die nächsten Zahlen nicht durchsucht. Der Bruchteil, z. B. .5, ist nicht im numerischen Token enthalten.
- Ein negatives start wird zu 0, start hinter dem Zeilenende wird zu text.Length und das Ergebnis ist 0. Die ursprüngliche Zeile ändert sich nicht.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ScanInt

Sucht die erste vorzeichenbehaftete decimal/hex-Nummer in der Zeichenfolge, beginnend an der Position.

Regex.Match gilt für Substring(start). Wenn beim ersten Treffer TryStr2Int nicht konvertiert werden kann, werden die nächsten Zahlen nicht durchsucht. Der Bruchteil, z. B. .5, ist nicht im numerischen Token enthalten.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ScanInt`.

#### 2. TryStr2Int

Regex.Match gilt für Substring(start). Wenn beim ersten Treffer TryStr2Int nicht konvertiert werden kann, werden die nächsten Zahlen nicht durchsucht. Der Bruchteil, z. B. .5, ist nicht im numerischen Token enthalten.

Integer ist die erste erkannte 32-Bit-Nummer. Es gibt keine Übereinstimmung oder die Nummer passt nicht - 0; eine echte Null ergibt auch 0.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; Funktion `TryStr2Int`.

Ein negatives start wird zu 0, start hinter dem Zeilenende wird zu text.Length und das Ergebnis ist 0. Die ursprüngliche Zeile ändert sich nicht.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Sucht die erste vorzeichenbehaftete decimal/hex-Nummer in der Zeichenfolge, beginnend an der Position.
#
# Integer ist die erste erkannte 32-Bit-Nummer. Es gibt keine Übereinstimmung oder die Nummer passt nicht - 0;
# eine echte Null ergibt auch 0.

Sub Main()
    # Sucht die erste vorzeichenbehaftete decimal/hex-Nummer in der Zeichenfolge, beginnend an der Position.

    # Sucht die erste vorzeichenbehaftete decimal/hex-Nummer in der Zeichenfolge, beginnend an der Position.
    UO.Print(UO.ScanInt("gold=123", 0))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Sucht die erste vorzeichenbehaftete decimal/hex-Nummer in der Zeichenfolge, beginnend an der Position.

### Explizite Option

```vb
# Explizite Option
#
# Sucht die erste vorzeichenbehaftete decimal/hex-Nummer in der Zeichenfolge, beginnend an der Position.
#
# Integer ist die erste erkannte 32-Bit-Nummer. Es gibt keine Übereinstimmung oder die Nummer passt nicht - 0;
# eine echte Null ergibt auch 0.

Sub Main()
    # Regex.Match gilt für Substring(start). Wenn die erste Übereinstimmung nicht konvertiert werden kann
    # TryStr2Int, die folgenden Nummern werden nicht durchsucht. Der Bruchteil, z. B. .5, ist nicht im numerischen Token enthalten.

    # Regex.Match gilt für Substring(start). Wenn beim ersten Treffer TryStr2Int nicht konvertiert werden kann, werden die nächsten Zahlen nicht durchsucht. Der Bruchteil, z. B. .5, ist nicht im numerischen Token enthalten.
    UO.Print(UO.ScanInt("-7 0xFF", 3))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Regex.Match gilt für Substring(start). Wenn beim ersten Treffer TryStr2Int nicht konvertiert werden kann, werden die nächsten Zahlen nicht durchsucht. Der Bruchteil, z. B. .5, ist nicht im numerischen Token enthalten.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Sucht die erste vorzeichenbehaftete decimal/hex-Nummer in der Zeichenfolge, beginnend an der Position.
#
# Integer ist die erste erkannte 32-Bit-Nummer. Es gibt keine Übereinstimmung oder die Nummer passt nicht - 0;
# eine echte Null ergibt auch 0.

Sub Main()
    # Ein negatives start wird zu 0, start hinter dem Zeilenende wird zu text.Length und das Ergebnis ist 0. Original
    # Die Zeile ändert sich nicht.

    # Ein negatives start wird zu 0, start hinter dem Zeilenende wird zu text.Length und das Ergebnis ist 0. Die ursprüngliche Zeile ändert sich nicht.
    Dim text = "count=0x20"
    Dim amount = UO.ScanInt(text, 6)
    UO.Print(amount)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ein negatives start wird zu 0, start hinter dem Zeilenende wird zu text.Length und das Ergebnis ist 0. Die ursprüngliche Zeile ändert sich nicht.

---

[ru](API-UO-ScanInt) · [en](API-UO-ScanInt-en) · [uk](API-UO-ScanInt-uk) · [de](API-UO-ScanInt-de) · [fr](API-UO-ScanInt-fr) · [it](API-UO-ScanInt-it) · [es](API-UO-ScanInt-es) · [zh-tw](API-UO-ScanInt-zh-tw) · [ja](API-UO-ScanInt-ja) · [ko](API-UO-ScanInt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
