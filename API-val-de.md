# val

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Analysiert die gesamte Zeichenfolge als Ganzzahl oder Bruch.

## Genaue Syntax

```text
val(str:String) -> Any
```

## Parameter

- `str` — Numerischer Text mit optionalem Vorzeichen, Leerzeichen, Dezimalpunkt und Exponent. Hex 0x wird nicht unterstützt: Verwenden Sie ASC(text,fallback) oder UO.Hex2Int.

## Rückgabewert

Integer, wenn Sie es geschafft haben, Int32 zu zerlegen; andernfalls Decimal, wenn es möglich wäre, double zu zerlegen; sonst Integer 0. Eine ungültige Eingabe ist durch ein Ergebnis nicht von der Zahl 0 zu unterscheiden. Innerhalb von Decimal wird der double verwendet, nicht der Finanztyp decimal.

## Verhalten

- Läuft lokal und greift nicht auf den Spieleserver zu. Die ursprüngliche Zeichenfolge ändert sich nicht: Das Ergebnis muss gespeichert oder weitergegeben werden.
- Linienpositionen und -längen werden in Einheiten von UTF-16 gezählt. Ein Symbol außerhalb von BMP, wie z. B. emoji, nimmt zwei Einheiten ein. Dies ist nicht die Anzahl der Bytes UTF-8.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. Val

Analysiert die gesamte Zeichenfolge als Ganzzahl oder Bruch.

Eingetragene Formulare:
```text
val(str:String) -> Any
```

Läuft lokal und greift nicht auf den Spieleserver zu. Die ursprüngliche Zeichenfolge ändert sich nicht: Das Ergebnis muss gespeichert oder weitergegeben werden.

Getestetes Fragment C#:
```csharp
public static InjectionValue Val(string str)
        {
            if (int.TryParse(str, NumberStyles.Integer, CultureInfo.InvariantCulture, out var integer))
                return new InjectionValue(integer);
            else if (double.TryParse(str, NumberStyles.Float, CultureInfo.InvariantCulture, out var dec))
                return new InjectionValue(dec);

            return InjectionValue.Zero;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; Funktion `Val`.

Integer, wenn Sie es geschafft haben, Int32 zu zerlegen; andernfalls Decimal, wenn es möglich wäre, double zu zerlegen; sonst Integer 0. Eine ungültige Eingabe ist durch ein Ergebnis nicht von der Zahl 0 zu unterscheiden. Innerhalb von Decimal wird der double verwendet, nicht der Finanztyp decimal.


## Beispiele

### Ganze Menge

```vb
# Ganze Menge
#
# Analysiert die gesamte Zeichenfolge als Ganzzahl oder Bruch.
#
# Integer, wenn Sie es geschafft haben, Int32 zu zerlegen; andernfalls Decimal, wenn es möglich wäre, double zu zerlegen; sonst
# Integer 0. Eine ungültige Eingabe ist durch ein Ergebnis nicht von der Zahl 0 zu unterscheiden. Innen Decimal
# Es wird double verwendet, nicht der Finanztyp decimal.

SUB Main()
    # Die gesamte Linie passt in Int32.
    # Erwartetes Ergebnis: 350 (Integer). result speichert das Ergebnis des Ausdrucks; Nur Print
    # zeigt es.

    VAR result = val('350')
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die gesamte Linie passt in Int32.
- Erwartetes Ergebnis: 350 (Integer). result speichert das Ergebnis des Ausdrucks; Print zeigt es nur.

### Bruch mit Exponent

```vb
# Bruch mit Exponent
#
# Analysiert die gesamte Zeichenfolge als Ganzzahl oder Bruch.
#
# Integer, wenn Sie es geschafft haben, Int32 zu zerlegen; andernfalls Decimal, wenn es möglich wäre, double zu zerlegen; sonst
# Integer 0. Eine ungültige Eingabe ist durch ein Ergebnis nicht von der Zahl 0 zu unterscheiden. Innen Decimal
# Es wird double verwendet, nicht der Finanztyp decimal.

SUB Main()
    # Der Exponent ist für die gebrochene Analyse zulässig; Punkt wird verwendet.
    # Erwartetes Ergebnis: 125 (Decimal). result speichert das Ergebnis des Ausdrucks; Nur Print
    # zeigt es.

    VAR result = val('1.25e2')
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Exponent ist für die gebrochene Analyse zulässig; Punkt wird verwendet.
- Erwartetes Ergebnis: 125 (Decimal). result speichert das Ergebnis des Ausdrucks; Print zeigt es nur.

### Text mit einem fremden Suffix

```vb
# Text mit einem fremden Suffix
#
# Analysiert die gesamte Zeichenfolge als Ganzzahl oder Bruch.
#
# Integer, wenn Sie es geschafft haben, Int32 zu zerlegen; andernfalls Decimal, wenn es möglich wäre, double zu zerlegen; sonst
# Integer 0. Eine ungültige Eingabe ist durch ein Ergebnis nicht von der Zahl 0 zu unterscheiden. Innen Decimal
# Es wird double verwendet, nicht der Finanztyp decimal.

SUB Main()
    # Im Gegensatz zu einigen BASIC-Implementierungen wird das 50-Präfix nicht separat extrahiert.
    # Erwartetes Ergebnis: 0 (Integer). result speichert das Ergebnis des Ausdrucks; Nur Print
    # zeigt es.

    VAR result = val('50 items')
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Im Gegensatz zu einigen BASIC-Implementierungen wird das 50-Präfix nicht separat extrahiert.
- Erwartetes Ergebnis: 0 (Integer). result speichert das Ergebnis des Ausdrucks; Print zeigt es nur.

---

[ru](API-val) · [en](API-val-en) · [uk](API-val-uk) · [de](API-val-de) · [fr](API-val-fr) · [it](API-val-it) · [es](API-val-es) · [zh-tw](API-val-zh-tw) · [ja](API-val-ja) · [ko](API-val-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
