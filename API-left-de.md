# left

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt einen Teil einer Zeichenfolge vom Anfang zurück.

## Genaue Syntax

```text
left(str:String, length:Integer) -> String
```

## Parameter

- `str` — Quelltext.
- `length` — Anzahl der Einheiten UTF-16. Ein negativer Wert wird durch 0 ersetzt; Zu groß ist durch die Länge der Zeichenfolge begrenzt.

## Rückgabewert

String – ausgewähltes Teil. length<=0 gibt eine leere Zeichenfolge zurück; mit length>=Len(str) wird der gesamte Quelltext zurückgegeben.

## Verhalten

- Läuft lokal und greift nicht auf den Spieleserver zu. Die ursprüngliche Zeichenfolge ändert sich nicht: Das Ergebnis muss gespeichert oder weitergegeben werden.
- Linienpositionen und -längen werden in Einheiten von UTF-16 gezählt. Ein Symbol außerhalb von BMP, wie z. B. emoji, nimmt zwei Einheiten ein. Dies ist nicht die Anzahl der Bytes UTF-8.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. Left

Gibt einen Teil einer Zeichenfolge vom Anfang zurück. Läuft lokal und greift nicht auf den Spieleserver zu. Die ursprüngliche Zeichenfolge ändert sich nicht: Das Ergebnis muss gespeichert oder weitergegeben werden. Linienpositionen und -längen werden in Einheiten von UTF-16 gezählt. Ein Symbol außerhalb von BMP, wie z. B. emoji, nimmt zwei Einheiten ein. Dies ist nicht die Anzahl der Bytes UTF-8.

```csharp
public static string Left(string str, int length)
        {
            if (str == null) str = string.Empty;
            length = Math.Max(0, length);
            length = str.Length < length ? str.Length : length;

            return str.Substring(0, length);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; Funktion `Left`.

Ergebnis des externen Befehls: String - ausgewähltes Teil. length<=0 gibt eine leere Zeichenfolge zurück; mit length>=Len(str) wird der gesamte Quelltext zurückgegeben.


## Beispiele

### Wählen Sie drei Zeichen aus

```vb
# Wählen Sie drei Zeichen aus
#
# Gibt einen Teil einer Zeichenfolge vom Anfang zurück.
#
# String – ausgewähltes Teil. length<=0 gibt eine leere Zeichenfolge zurück; mit
# length>=Len(str) wird der gesamte Quelltext zurückgegeben.

SUB Main()
    # str="abcdef", length=3; Das Lesen beginnt von vorne.
    # Erwartetes Ergebnis: Zeichenfolge abc. result speichert das Ergebnis des Ausdrucks; Print
    # zeigt es nur.

    # str="abcdef", length=3; Das Lesen beginnt von vorne.
    VAR result = left('abcdef', 3)
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- str="abcdef", length=3; Das Lesen beginnt von vorne.
- Erwartetes Ergebnis: Zeichenfolge abc. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur.

### Länge länger als Text

```vb
# Länge länger als Text
#
# Gibt einen Teil einer Zeichenfolge vom Anfang zurück.
#
# String – ausgewähltes Teil. length<=0 gibt eine leere Zeichenfolge zurück; mit
# length>=Len(str) wird der gesamte Quelltext zurückgegeben.

SUB Main()
    # length=100 ist auf drei verfügbare Symbole beschränkt.
    # Erwartetes Ergebnis: Zeichenfolge abc. result speichert das Ergebnis des Ausdrucks; Print
    # zeigt es nur.

    # length=100 ist auf drei verfügbare Symbole beschränkt.
    VAR result = left('abc', 100)
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- length=100 ist auf drei verfügbare Symbole beschränkt.
- Erwartetes Ergebnis: Zeichenfolge abc. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur.

### Nullmenge

```vb
# Nullmenge
#
# Gibt einen Teil einer Zeichenfolge vom Anfang zurück.
#
# String – ausgewähltes Teil. length<=0 gibt eine leere Zeichenfolge zurück; mit
# length>=Len(str) wird der gesamte Quelltext zurückgegeben.

SUB Main()
    # Null bedeutet den leeren Teil, nicht die gesamte Zeichenfolge.
    # Erwartetes Ergebnis: leere Zeichenfolge. result speichert das Ergebnis des Ausdrucks; Print
    # zeigt es nur an.

    # Null bedeutet den leeren Teil, nicht die gesamte Zeichenfolge.
    VAR result = left('abc', 0)
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Null bedeutet den leeren Teil, nicht die gesamte Zeichenfolge.
- Erwartetes Ergebnis: leere Zeichenfolge. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur an.

---

[ru](API-left) · [en](API-left-en) · [uk](API-left-uk) · [de](API-left-de) · [fr](API-left-fr) · [it](API-left-it) · [es](API-left-es) · [zh-tw](API-left-zh-tw) · [ja](API-left-ja) · [ko](API-left-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
