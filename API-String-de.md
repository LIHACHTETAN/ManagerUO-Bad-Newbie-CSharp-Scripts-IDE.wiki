# String

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Wiederholt ein Zeichen eine angegebene Anzahl von Malen.

## Genaue Syntax

```text
String(count:Integer, characterCode:Integer) -> String
String(count:Integer, value:String) -> String
```

## Parameter

- `count` — Anzahl der Wiederholungen; <=0 gibt eine leere Zeichenfolge aus. Sehr große Zahlen erfordern viel Speicher.
- `value` — Die Zeichenfolgenform übernimmt nur den ersten UTF-16 von value, die leere Zeichenfolge wählt NUL aus. Die numerische Form begrenzt characterCode auf den Bereich 0..65535; Dies ist ein UTF-16 char, im Gegensatz zu Chr mit dem vollständigen Unicode-Code.
- `characterCode` — Die Zeichenfolgenform übernimmt nur den ersten UTF-16 von value, die leere Zeichenfolge wählt NUL aus. Die numerische Form begrenzt characterCode auf den Bereich 0..65535; Dies ist ein UTF-16 char, im Gegensatz zu Chr mit dem vollständigen Unicode-Code.

## Rückgabewert

String - count Wiederholungen eines char. Die Zeile "abc" wiederholt nur "a", nicht den gesamten Text. Für ein vollständiges Unicode-Zeichen außerhalb von BMP ist dieser Befehl kein Ersatz für Chr.

## Verhalten

- Läuft lokal und greift nicht auf den Spieleserver zu. Die ursprüngliche Zeichenfolge ändert sich nicht: Das Ergebnis muss gespeichert oder weitergegeben werden.
- Linienpositionen und -längen werden in Einheiten von UTF-16 gezählt. Ein Symbol außerhalb von BMP, wie z. B. emoji, nimmt zwei Einheiten ein. Dies ist nicht die Anzahl der Bytes UTF-8.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. BasicString

Wiederholt ein Zeichen eine angegebene Anzahl von Malen. Läuft lokal und greift nicht auf den Spieleserver zu. Die ursprüngliche Zeichenfolge ändert sich nicht: Das Ergebnis muss gespeichert oder weitergegeben werden. Linienpositionen und -längen werden in Einheiten von UTF-16 gezählt. Ein Symbol außerhalb von BMP, wie z. B. emoji, nimmt zwei Einheiten ein. Dies ist nicht die Anzahl der Bytes UTF-8.

```csharp
private static string BasicString(int count, string value)
            => new string(string.IsNullOrEmpty(value) ? '\0' : value[0], Math.Max(0, count));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `BasicString`.

#### 2. BasicString

Die `BasicString`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
private static string BasicString(int count, int characterCode)
            => new string((char)Math.Max(char.MinValue, Math.Min(char.MaxValue, characterCode)), Math.Max(0, count));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `BasicString`.

Ergebnis des externen Befehls: String - count Wiederholungen eines char. Die Zeile "abc" wiederholt nur "a", nicht den gesamten Text. Für ein vollständiges Unicode-Zeichen außerhalb von BMP ist dieser Befehl kein Ersatz für Chr.


## Beispiele

### Trennlinie

```vb
# Trennlinie
#
# Wiederholt ein Zeichen eine angegebene Anzahl von Malen.
#
# String - count Wiederholungen eines char. Die Zeile "abc" wiederholt nur "a", nicht den
# gesamten Text. Für ein vollständiges Unicode-Zeichen außerhalb von BMP ist dieser Befehl kein
# Ersatz für Chr.

SUB Main()
    # count=5, value="-".
    # Erwartetes Ergebnis: Zeichenfolge -----. result speichert das Ergebnis des Ausdrucks; Print
    # zeigt es nur an.

    # count=5, value="-".
    VAR result = String(5, '-')
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- count=5, value="-".
- Erwartetes Ergebnis: Zeichenfolge -----. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur an.

### Numerischer Zeichencode

```vb
# Numerischer Zeichencode
#
# Wiederholt ein Zeichen eine angegebene Anzahl von Malen.
#
# String - count Wiederholungen eines char. Die Zeile "abc" wiederholt nur "a", nicht den
# gesamten Text. Für ein vollständiges Unicode-Zeichen außerhalb von BMP ist dieser Befehl kein
# Ersatz für Chr.

SUB Main()
    # characterCode=65 bedeutet A, count=3.
    # Erwartetes Ergebnis: Zeichenfolge AAA. result speichert das Ergebnis des Ausdrucks; Print
    # zeigt es nur.

    # characterCode=65 bedeutet A, count=3.
    VAR result = String(3, 65)
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- characterCode=65 bedeutet A, count=3.
- Erwartetes Ergebnis: Zeichenfolge AAA. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur.

### Mehrstellige Zeichenfolge

```vb
# Mehrstellige Zeichenfolge
#
# Wiederholt ein Zeichen eine angegebene Anzahl von Malen.
#
# String - count Wiederholungen eines char. Die Zeile "abc" wiederholt nur "a", nicht den
# gesamten Text. Für ein vollständiges Unicode-Zeichen außerhalb von BMP ist dieser Befehl kein
# Ersatz für Chr.

SUB Main()
    # Es wird nur die erste Einheit UTF-16 von value übernommen.
    # Erwartetes Ergebnis: Zeichenfolge aaa. result speichert das Ergebnis des Ausdrucks; Print
    # zeigt es nur.

    # Es wird nur die erste Einheit UTF-16 von value übernommen.
    VAR result = String(3, 'abc')
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es wird nur die erste Einheit UTF-16 von value übernommen.
- Erwartetes Ergebnis: Zeichenfolge aaa. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur.

---

[ru](API-String) · [en](API-String-en) · [uk](API-String-uk) · [de](API-String-de) · [fr](API-String-fr) · [it](API-String-it) · [es](API-String-es) · [zh-tw](API-String-zh-tw) · [ja](API-String-ja) · [ko](API-String-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
