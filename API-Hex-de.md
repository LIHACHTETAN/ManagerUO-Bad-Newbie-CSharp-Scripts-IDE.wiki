# Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Formatiert eine Ganzzahl in hexadezimalen Text.

## Genaue Syntax

```text
Hex(value:Integer) -> String
```

## Parameter

- `value` — Vorzeichenbehaftete Ganzzahl Int32. Negative Werte werden durch ihre Zweierkomplement-Bits 32 dargestellt.

## Rückgabewert

String – Zahlen 0..9/A..F ohne das 0x-Präfix und ohne feste Mindestbreite. Hex(0) ergibt "0", Hex(-1) - "FFFFFFFF". Dies ist Text, nicht graphic und nicht serial selbst.

## Verhalten

- Läuft lokal und greift nicht auf den Spieleserver zu. Die ursprüngliche Zeichenfolge ändert sich nicht: Das Ergebnis muss gespeichert oder weitergegeben werden.
- Linienpositionen und -längen werden in Einheiten von UTF-16 gezählt. Ein Symbol außerhalb von BMP, wie z. B. emoji, nimmt zwei Einheiten ein. Dies ist nicht die Anzahl der Bytes UTF-8.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. Register

Formatiert eine Ganzzahl in hexadezimalen Text. Läuft lokal und greift nicht auf den Spieleserver zu. Die ursprüngliche Zeichenfolge ändert sich nicht: Das Ergebnis muss gespeichert oder weitergegeben werden. Linienpositionen und -längen werden in Einheiten von UTF-16 gezählt. Ein Symbol außerhalb von BMP, wie z. B. emoji, nimmt zwei Einheiten ein. Dies ist nicht die Anzahl der Bytes UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("IsNumeric", (Func<InjectionValue, int>)BasicIsNumeric));
            metadata.Add(new NativeSubrutineDefinition("Hex", (Func<int, string>)(value => value.ToString("X", CultureInfo.InvariantCulture))));
            metadata.Add(new NativeSubrutineDefinition("Sin", 1,
                values => new InjectionValue(Math.Sin(BasicDouble(values[0]))), new[] { "radians" },
                new[] { "CALCULATION -> Math.Sin(radians)",
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `Register`.

Ergebnis des externen Befehls: String - Zahlen 0..9/A..F ohne das 0x-Präfix und ohne feste Mindestbreite. Hex(0) ergibt "0", Hex(-1) - "FFFFFFFF". Dies ist Text, nicht graphic und nicht serial selbst.


## Beispiele

### Grafik type als hex

```vb
# Grafik type als hex
#
# Formatiert eine Ganzzahl in hexadezimalen Text.
#
# String – Zahlen 0..9/A..F ohne das 0x-Präfix und ohne feste Mindestbreite. Hex(0) ergibt "0",
# Hex(-1) - "FFFFFFFF". Dies ist Text, nicht graphic und nicht serial selbst.

SUB Main()
    # 3821 ist der Dezimalwert von 0x0EED.
    # Erwartetes Ergebnis: Zeichenfolge EED. result speichert das Ergebnis des Ausdrucks; Print
    # zeigt es nur.

    # 3821 ist der Dezimalwert von 0x0EED.
    VAR result = Hex(3821)
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 3821 ist der Dezimalwert von 0x0EED.
- Erwartetes Ergebnis: Zeichenfolge EED. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur.

### Präfix für die Ausgabe serial hinzufügen

```vb
# Präfix für die Ausgabe serial hinzufügen
#
# Formatiert eine Ganzzahl in hexadezimalen Text.
#
# String – Zahlen 0..9/A..F ohne das 0x-Präfix und ohne feste Mindestbreite. Hex(0) ergibt "0",
# Hex(-1) - "FFFFFFFF". Dies ist Text, nicht graphic und nicht serial selbst.

SUB Main()
    # Das Präfix wird explizit hinzugefügt; Zahl speichert alle 32 Bits.
    # Erwartetes Ergebnis: Zeichenfolge 0x40001234. result speichert das Ergebnis des Ausdrucks;
    # Print zeigt es nur an.

    # Das Präfix wird explizit hinzugefügt; Zahl speichert alle 32 Bits.
    VAR result = '0x' + Hex(0x40001234)
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Präfix wird explizit hinzugefügt; Zahl speichert alle 32 Bits.
- Erwartetes Ergebnis: Zeichenfolge 0x40001234. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur an.

### Vorzeichenbehafteter negativer Wert

```vb
# Vorzeichenbehafteter negativer Wert
#
# Formatiert eine Ganzzahl in hexadezimalen Text.
#
# String – Zahlen 0..9/A..F ohne das 0x-Präfix und ohne feste Mindestbreite. Hex(0) ergibt "0",
# Hex(-1) - "FFFFFFFF". Dies ist Text, nicht graphic und nicht serial selbst.

SUB Main()
    # -1 wird als die acht hex-Ziffern des bikomplementären Int32 dargestellt.
    # Erwartetes Ergebnis: Zeichenfolge FFFFFFFF. result speichert das Ergebnis des Ausdrucks; Print
    # zeigt es nur.

    # -1 wird als die acht hex-Ziffern des bikomplementären Int32 dargestellt.
    VAR result = Hex(-1)
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- -1 wird als die acht hex-Ziffern des bikomplementären Int32 dargestellt.
- Erwartetes Ergebnis: Zeichenfolge FFFFFFFF. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur.

---

[ru](API-Hex) · [en](API-Hex-en) · [uk](API-Hex-uk) · [de](API-Hex-de) · [fr](API-Hex-fr) · [it](API-Hex-it) · [es](API-Hex-es) · [zh-tw](API-Hex-zh-tw) · [ja](API-Hex-ja) · [ko](API-Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
