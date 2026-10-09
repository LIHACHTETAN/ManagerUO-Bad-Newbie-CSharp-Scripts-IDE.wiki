# CStr

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Konvertiert den Skriptwert in Text.

## Genaue Syntax

```text
CStr(value:Any) -> String
```

## Parameter

- `value` — Beliebiger Wert von BASIC: Zahl, String, Array, Object oder Unit.

## Rückgabewert

String: Zahlen werden unabhängig von der Sprache formatiert Windows, mit einem Punkt bei Brüchen; Die Zeile wird gespeichert. Array verbindet den Text von Elementen mit dem Symbol |, Object gibt den Namen des Objekttyps an, Unit gibt den Text <unit> an. Dies ist eine Ausgabedarstellung, keine umkehrbare Serialisierung von Arrays.

## Verhalten

- Die Zahlenformatierung ist ortsunabhängig. Für ein explizites hex ohne Präfix verwenden Sie Hex.
- Trennzeichen | Innerhalb von Array-Elementen wird kein Escapezeichen verwendet. Verwenden Sie zum Speichern strukturierter Daten explizite Felder, anstatt CStr(Array) zu analysieren.
- Ein zirkuläres Array (das sich direkt oder indirekt selbst enthält) und die Verschachtelung von mehr als 256-Ebenen führt zu einem Skriptfehler. Das gleiche verschachtelte Array mit zwei unabhängigen Elementen ist akzeptabel.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. Register

Konvertiert den Skriptwert in Text. Die Zahlenformatierung ist ortsunabhängig. Für ein explizites hex ohne Präfix verwenden Sie Hex. Trennzeichen | Innerhalb von Array-Elementen wird kein Escapezeichen verwendet. Verwenden Sie zum Speichern strukturierter Daten explizite Felder, anstatt CStr(Array) zu analysieren. Ein zirkuläres Array (das sich direkt oder indirekt selbst enthält) und die Verschachtelung von mehr als 256-Ebenen führt zu einem Skriptfehler. Das gleiche verschachtelte Array mit zwei unabhängigen Elementen ist akzeptabel.

```csharp
            metadata.Add(new NativeSubrutineDefinition("CLng", (Func<InjectionValue, int>)(value => BasicInteger(Math.Round(BasicDouble(value), MidpointRounding.AwayFromZero), "CLng"))));
            metadata.Add(new NativeSubrutineDefinition("CStr", (Func<InjectionValue, string>)(value => value.ToString())));
            metadata.Add(new NativeSubrutineDefinition("CBool", (Func<InjectionValue, int>)(value => BasicDouble(value) != 0 ? 1 : 0)));
            metadata.Add(new NativeSubrutineDefinition("IsNumeric", (Func<InjectionValue, int>)BasicIsNumeric));
            metadata.Add(new NativeSubrutineDefinition("Hex", (Func<int, string>)(value => value.ToString("X", CultureInfo.InvariantCulture))));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `Register`.

Ergebnis des externen Befehls: String: Zahlen werden unabhängig von der Sprache formatiert Windows, mit einem Punkt an den Brüchen; Die Zeile wird gespeichert. Array verbindet den Text von Elementen mit dem Symbol |, Object gibt den Namen des Objekttyps an, Unit gibt den Text <unit> an. Dies ist eine Ausgabedarstellung, keine umkehrbare Serialisierung von Arrays.


## Beispiele

### Bruchzahl in einer beliebigen Schnittstellensprache

```vb
# Bruchzahl in einer beliebigen Schnittstellensprache
#
# Konvertiert den Skriptwert in Text.
#
# String: Zahlen werden unabhängig von der Sprache formatiert Windows, mit einem Punkt bei
# Brüchen; Die Zeile wird gespeichert. Array verbindet den Text von Elementen mit dem Symbol |,
# Object gibt den Namen des Objekttyps an, Unit gibt den Text <unit> an. Dies ist eine
# Ausgabedarstellung, keine umkehrbare Serialisierung von Arrays.

SUB Main()
    # value - Decimal. Das Dezimaltrennzeichen ist immer ein Punkt.
    # Erwartetes Ergebnis: Zeichenfolge -1.25. result speichert das Ergebnis des Ausdrucks; Print
    # zeigt es nur an.

    # value - Decimal. Das Dezimaltrennzeichen ist immer ein Punkt.
    VAR result = CStr(-1.25)
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- value - Decimal. Das Dezimaltrennzeichen ist immer ein Punkt.
- Erwartetes Ergebnis: Zeichenfolge -1.25. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur an.

### Verfassen Sie eine Nachricht mit einer Nummer

```vb
# Verfassen Sie eine Nachricht mit einer Nummer
#
# Konvertiert den Skriptwert in Text.
#
# String: Zahlen werden unabhängig von der Sprache formatiert Windows, mit einem Punkt bei
# Brüchen; Die Zeile wird gespeichert. Array verbindet den Text von Elementen mit dem Symbol |,
# Object gibt den Namen des Objekttyps an, Unit gibt den Text <unit> an. Dies ist eine
# Ausgabedarstellung, keine umkehrbare Serialisierung von Arrays.

SUB Main()
    # CStr konvertiert Integer, um eine Verbindung zur Signatur herzustellen.
    # Erwartetes Ergebnis: Zeichenfolge Amount: 50. result speichert das Ergebnis des Ausdrucks;
    # Print zeigt es nur.

    # CStr konvertiert Integer, um eine Verbindung zur Signatur herzustellen.
    VAR result = 'Amount: ' + CStr(50)
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- CStr konvertiert Integer, um eine Verbindung zur Signatur herzustellen.
- Erwartetes Ergebnis: Zeichenfolge Amount: 50. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur.

### Speichern Sie die Zeichenfolge, ohne sie erneut zu analysieren

```vb
# Speichern Sie die Zeichenfolge, ohne sie erneut zu analysieren
#
# Konvertiert den Skriptwert in Text.
#
# String: Zahlen werden unabhängig von der Sprache formatiert Windows, mit einem Punkt bei
# Brüchen; Die Zeile wird gespeichert. Array verbindet den Text von Elementen mit dem Symbol |,
# Object gibt den Namen des Objekttyps an, Unit gibt den Text <unit> an. Dies ist eine
# Ausgabedarstellung, keine umkehrbare Serialisierung von Arrays.

SUB Main()
    # Die Eingabe ist bereits String: hex wird nicht in Dezimalzahl konvertiert.
    # Erwartetes Ergebnis: Zeichenfolge 0x0EED. result speichert das Ergebnis des Ausdrucks; Print
    # zeigt es nur an.

    # Die Eingabe ist bereits String: hex wird nicht in Dezimalzahl konvertiert.
    VAR result = CStr('0x0EED')
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Eingabe ist bereits String: hex wird nicht in Dezimalzahl konvertiert.
- Erwartetes Ergebnis: Zeichenfolge 0x0EED. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur an.

---

[ru](API-CStr) · [en](API-CStr-en) · [uk](API-CStr-uk) · [de](API-CStr-de) · [fr](API-CStr-fr) · [it](API-CStr-it) · [es](API-CStr-es) · [zh-tw](API-CStr-zh-tw) · [ja](API-CStr-ja) · [ko](API-CStr-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
