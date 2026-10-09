# Space

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Erstellt eine Zeichenfolge aus regulären Leerzeichen.

## Genaue Syntax

```text
Space(count:Integer) -> String
```

## Parameter

- `count` — Anzahl der Leerzeichen U+0020. <=0 gibt eine leere Zeichenfolge aus. Größere Werte erfordern eine entsprechende Menge an Speicher.

## Rückgabewert

String aus count-Leerzeichen oder eine leere Zeichenfolge mit count<=0. Dies ist keine Ausführungspause.

## Verhalten

- Läuft lokal und greift nicht auf den Spieleserver zu. Die ursprüngliche Zeichenfolge ändert sich nicht: Das Ergebnis muss gespeichert oder weitergegeben werden.
- Linienpositionen und -längen werden in Einheiten von UTF-16 gezählt. Ein Symbol außerhalb von BMP, wie z. B. emoji, nimmt zwei Einheiten ein. Dies ist nicht die Anzahl der Bytes UTF-8.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. Register

Erstellt eine Zeichenfolge aus regulären Leerzeichen. Läuft lokal und greift nicht auf den Spieleserver zu. Die ursprüngliche Zeichenfolge ändert sich nicht: Das Ergebnis muss gespeichert oder weitergegeben werden. Linienpositionen und -längen werden in Einheiten von UTF-16 gezählt. Ein Symbol außerhalb von BMP, wie z. B. emoji, nimmt zwei Einheiten ein. Dies ist nicht die Anzahl der Bytes UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Replace", (Func<string, string, string, string>)BasicReplace));
            metadata.Add(new NativeSubrutineDefinition("Space", (Func<int, string>)(count => new string(' ', Math.Max(0, count)))));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, string, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, int, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("Abs", (Func<InjectionValue, InjectionValue>)BasicAbs));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `Register`.

Ergebnis des externen Befehls: String aus count Leerzeichen, oder eine Leerzeile mit count<=0. Dies ist keine Ausführungspause.


## Beispiele

### Geteilte Signaturen

```vb
# Geteilte Signaturen
#
# Erstellt eine Zeichenfolge aus regulären Leerzeichen.
#
# String aus count-Leerzeichen oder eine leere Zeichenfolge mit count<=0. Dies ist keine
# Ausführungspause.

SUB Main()
    # count=3 fügt drei Leerzeichen zwischen A und B ein.
    # Erwartetes Ergebnis: Zeichenfolge A B. result speichert das Ergebnis des Ausdrucks; Print
    # zeigt es nur.

    # count=3 fügt drei Leerzeichen zwischen A und B ein.
    VAR result = 'A' + Space(3) + 'B'
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- count=3 fügt drei Leerzeichen zwischen A und B ein.
- Erwartetes Ergebnis: Zeichenfolge A B. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur.

### Länge prüfen

```vb
# Länge prüfen
#
# Erstellt eine Zeichenfolge aus regulären Leerzeichen.
#
# String aus count-Leerzeichen oder eine leere Zeichenfolge mit count<=0. Dies ist keine
# Ausführungspause.

SUB Main()
    # Fünf Felder nehmen fünf Einheiten ein UTF-16.
    # Erwartetes Ergebnis: 5. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur an.

    # Fünf Felder nehmen fünf Einheiten ein UTF-16.
    VAR result = Len(Space(5))
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Fünf Felder nehmen fünf Einheiten ein UTF-16.
- Erwartetes Ergebnis: 5. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur an.

### Nullmenge

```vb
# Nullmenge
#
# Erstellt eine Zeichenfolge aus regulären Leerzeichen.
#
# String aus count-Leerzeichen oder eine leere Zeichenfolge mit count<=0. Dies ist keine
# Ausführungspause.

SUB Main()
    # Null erzeugt eine leere Zeichenfolge.
    # Erwartetes Ergebnis: 0. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur an.

    # Null erzeugt eine leere Zeichenfolge.
    VAR result = Len(Space(0))
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Null erzeugt eine leere Zeichenfolge.
- Erwartetes Ergebnis: 0. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur an.

---

[ru](API-Space) · [en](API-Space-en) · [uk](API-Space-uk) · [de](API-Space-de) · [fr](API-Space-fr) · [it](API-Space-it) · [es](API-Space-es) · [zh-tw](API-Space-zh-tw) · [ja](API-Space-ja) · [ko](API-Space-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
