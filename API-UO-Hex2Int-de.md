# UO.Hex2Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Konvertiert einen numerischen Wert oder numerischen Text in Integer.

## Genaue Syntax

```text
UO.Hex2Int(value:Any) -> Integer
```

## Parameter

- `value` — Integer, Decimal, decimal-Text oder hex-Text mit 0x. Leerzeichen an den Rändern und am Schild sind erlaubt. Alias-Strings "self"/"lasttarget" sind hier nicht erlaubt.

## Rückgabewert

Integer mit 32-Bits; hex 0xFFFFFFFF ergibt -1. Decimal wird mit einer Bereichsprüfung auf Null gekürzt. Array und Unit in NumberConversions.ToInt ergeben 0.

## Verhalten

- Trotz des Namens wird Dezimaltext akzeptiert. Ungültiger Text ergibt FormatException, nicht unterstützter Typ - InvalidCastException; Überlauf Decimal – Konvertierungsfehler.
- Umgekehrte Formatierung – UO.Int2Hex. Eine Transformation beweist nicht die Existenz eines Objekts.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. Hex2Int

Konvertiert einen numerischen Wert oder numerischen Text in Integer.

Trotz des Namens wird Dezimaltext akzeptiert. Ungültiger Text ergibt FormatException, nicht unterstützter Typ - InvalidCastException; Überlauf Decimal – Konvertierungsfehler.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Hex2Int`.

#### 2. ToInt

Trotz des Namens wird Dezimaltext akzeptiert. Ungültiger Text ergibt FormatException, nicht unterstützter Typ - InvalidCastException; Überlauf Decimal – Konvertierungsfehler.

Umgekehrte Formatierung – UO.Int2Hex. Eine Transformation beweist nicht die Existenz eines Objekts.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; Funktion `ToInt`.

#### 3. TryStr2Int

Umgekehrte Formatierung – UO.Int2Hex. Eine Transformation beweist nicht die Existenz eines Objekts.

Integer mit 32-Bits; hex 0xFFFFFFFF ergibt -1. Decimal wird mit einer Bereichsprüfung auf Null gekürzt. Array und Unit in NumberConversions.ToInt ergeben 0.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; Funktion `TryStr2Int`.

Umgekehrte Formatierung – UO.Int2Hex. Eine Transformation beweist nicht die Existenz eines Objekts.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Konvertiert einen numerischen Wert oder numerischen Text in Integer.
#
# Integer mit 32-Bits; hex 0xFFFFFFFF ergibt -1. Decimal wird mit einer Bereichsprüfung auf Null gekürzt.
# Array und Unit in NumberConversions.ToInt ergeben 0.

Sub Main()
    # Konvertiert einen numerischen Wert oder numerischen Text in Integer.

    # Konvertiert einen numerischen Wert oder numerischen Text in Integer.
    UO.Print(UO.Hex2Int("0x40001234"))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Konvertiert einen numerischen Wert oder numerischen Text in Integer.

### Explizite Option

```vb
# Explizite Option
#
# Konvertiert einen numerischen Wert oder numerischen Text in Integer.
#
# Integer mit 32-Bits; hex 0xFFFFFFFF ergibt -1. Decimal wird mit einer Bereichsprüfung auf Null gekürzt.
# Array und Unit in NumberConversions.ToInt ergeben 0.

Sub Main()
    # Trotz des Namens wird Dezimaltext akzeptiert. Der falsche Text ergibt FormatException,
    # nicht unterstützter Typ – InvalidCastException; Überlauf Decimal – Konvertierungsfehler.

    # Trotz des Namens wird Dezimaltext akzeptiert. Ungültiger Text ergibt FormatException, nicht unterstützter Typ - InvalidCastException; Überlauf Decimal – Konvertierungsfehler.
    UO.Print(UO.Hex2Int("255"))
    UO.Print(UO.Hex2Int("0xFFFFFFFF"))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Trotz des Namens wird Dezimaltext akzeptiert. Ungültiger Text ergibt FormatException, nicht unterstützter Typ - InvalidCastException; Überlauf Decimal – Konvertierungsfehler.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Konvertiert einen numerischen Wert oder numerischen Text in Integer.
#
# Integer mit 32-Bits; hex 0xFFFFFFFF ergibt -1. Decimal wird mit einer Bereichsprüfung auf Null gekürzt.
# Array und Unit in NumberConversions.ToInt ergeben 0.

Sub Main()
    # Umgekehrte Formatierung – UO.Int2Hex. Eine Transformation beweist nicht die Existenz eines Objekts.

    # Umgekehrte Formatierung – UO.Int2Hex. Eine Transformation beweist nicht die Existenz eines Objekts.
    Dim number = UO.Hex2Int("0x000000FF")
    UO.Print(UO.Int2Hex(number))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Umgekehrte Formatierung – UO.Int2Hex. Eine Transformation beweist nicht die Existenz eines Objekts.

---

[ru](API-UO-Hex2Int) · [en](API-UO-Hex2Int-en) · [uk](API-UO-Hex2Int-uk) · [de](API-UO-Hex2Int-de) · [fr](API-UO-Hex2Int-fr) · [it](API-UO-Hex2Int-it) · [es](API-UO-Hex2Int-es) · [zh-tw](API-UO-Hex2Int-zh-tw) · [ja](API-UO-Hex2Int-ja) · [ko](API-UO-Hex2Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
