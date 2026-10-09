# UO.Int2Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Formatiert Integer als hexadecimal serial-Zeichenfolge.

## Genaue Syntax

```text
UO.Int2Hex(value:Any) -> String
```

## Parameter

- `value` — Integer oder numerisch/hex-Text; Decimal wird durch eine Überlaufprüfung auf Null gekürzt. Der Objektalias kann nicht gefunden werden.

## Rückgabewert

String "0xXXXXXXXX": acht hex Ziffern, alle 32 Bits Integer. Ein negativer Wert wird im Zweierkomplement dargestellt.

## Verhalten

- NumberConversions.ToInt führt die Konvertierung durch, dann verwendet ToHex das X8-Format. Beispielsweise ergibt -1 "0xFFFFFFFF". Ungültiger numerischer Text verursacht einen Fehler; Dies ist kein Test für die Existenz von serial.
- Um eine Zahl darzustellen, reicht die Umrechnung aus; Die Anwesenheit des Objekts wird von UO.Exists separat geprüft.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. Int2Hex

Formatiert Integer als hexadecimal serial-Zeichenfolge.

NumberConversions.ToInt führt die Konvertierung durch, dann verwendet ToHex das X8-Format. Beispielsweise ergibt -1 "0xFFFFFFFF". Ungültiger numerischer Text verursacht einen Fehler; Dies ist kein Test für die Existenz von serial.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Int2Hex`.

#### 2. ToInt

NumberConversions.ToInt führt die Konvertierung durch, dann verwendet ToHex das X8-Format. Beispielsweise ergibt -1 "0xFFFFFFFF". Ungültiger numerischer Text verursacht einen Fehler; Dies ist kein Test für die Existenz von serial.

Um eine Zahl darzustellen, reicht die Umrechnung aus; Die Anwesenheit des Objekts wird von UO.Exists separat geprüft.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; Funktion `ToInt`.

#### 3. ToHex

Um eine Zahl darzustellen, reicht die Umrechnung aus; Die Anwesenheit des Objekts wird von UO.Exists separat geprüft.

String "0xXXXXXXXX": acht hex Ziffern, alle 32 Bits Integer. Ein negativer Wert wird im Zweierkomplement dargestellt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; Funktion `ToHex`.

Um eine Zahl darzustellen, reicht die Umrechnung aus; Die Anwesenheit des Objekts wird von UO.Exists separat geprüft.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Formatiert Integer als hexadecimal serial-Zeichenfolge.
#
# String "0xXXXXXXXX": acht hex Ziffern, alle 32 Bits Integer. Negativer Wert dargestellt
# im zusätzlichen Code.

Sub Main()
    # Formatiert Integer als hexadecimal serial-Zeichenfolge.

    # Formatiert Integer als hexadecimal serial-Zeichenfolge.
    UO.Print(UO.Int2Hex(1073746484))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Formatiert Integer als hexadecimal serial-Zeichenfolge.

### Explizite Option

```vb
# Explizite Option
#
# Formatiert Integer als hexadecimal serial-Zeichenfolge.
#
# String "0xXXXXXXXX": acht hex Ziffern, alle 32 Bits Integer. Negativer Wert dargestellt
# im zusätzlichen Code.

Sub Main()
    # NumberConversions.ToInt führt die Konvertierung durch, dann verwendet ToHex das X8-Format. Zum Beispiel
    # -1 ergibt "0xFFFFFFFF". Ungültiger numerischer Text verursacht einen Fehler; Dies ist keine Existenzprüfung
    # serial.

    # NumberConversions.ToInt führt die Konvertierung durch, dann verwendet ToHex das X8-Format. Beispielsweise ergibt -1 "0xFFFFFFFF". Ungültiger numerischer Text verursacht einen Fehler; Dies ist kein Test für die Existenz von serial.
    UO.Print(UO.Int2Hex(-1))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- NumberConversions.ToInt führt die Konvertierung durch, dann verwendet ToHex das X8-Format. Beispielsweise ergibt -1 "0xFFFFFFFF". Ungültiger numerischer Text verursacht einen Fehler; Dies ist kein Test für die Existenz von serial.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Formatiert Integer als hexadecimal serial-Zeichenfolge.
#
# String "0xXXXXXXXX": acht hex Ziffern, alle 32 Bits Integer. Negativer Wert dargestellt
# im zusätzlichen Code.

Sub Main()
    # Um eine Zahl darzustellen, reicht die Umrechnung aus; die Anwesenheit des Objekts wird geprüft UO.Exists
    # separat.

    # Um eine Zahl darzustellen, reicht die Umrechnung aus; Die Anwesenheit des Objekts wird von UO.Exists separat geprüft.
    Dim encoded = UO.Int2Hex(255)
    UO.Print(encoded)
    UO.Print(UO.Hex2Int(encoded))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Um eine Zahl darzustellen, reicht die Umrechnung aus; Die Anwesenheit des Objekts wird von UO.Exists separat geprüft.

---

[ru](API-UO-Int2Hex) · [en](API-UO-Int2Hex-en) · [uk](API-UO-Int2Hex-uk) · [de](API-UO-Int2Hex-de) · [fr](API-UO-Int2Hex-fr) · [it](API-UO-Int2Hex-it) · [es](API-UO-Int2Hex-es) · [zh-tw](API-UO-Int2Hex-zh-tw) · [ja](API-UO-Int2Hex-ja) · [ko](API-UO-Int2Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
