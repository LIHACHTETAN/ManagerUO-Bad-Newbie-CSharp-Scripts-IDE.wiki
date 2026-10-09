# UO.EUO2Inj

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Dekodiert die Literalnotation EasyUO in der Basis 26 mit A=0.

## Genaue Syntax

```text
UO.EUO2Inj(easyValue:Any) -> String
```

## Parameter

- `easyValue` — Zeichenfolge/Wert EasyUO. Buchstaben werden in Großbuchstaben umgewandelt; Nicht-Buchstabenzeichen werden übersprungen.

## Rückgabewert

String – hex-Zeichenfolge Injection des resultierenden serial.

## Verhalten

- Berechnet nacheinander value=value*26+(letter-A). Der uint-Akkumulator läuft mit unchecked, sodass der Überlauf die 32-Bits umschließt. Ein leerer String und ein String ohne Buchstaben ergeben 0. Sucht nicht nach irgendwelchen Objekten auf der Welt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. EUO2Inj

Dekodiert die Buchstabennotation EasyUO zur Basis 26 mit A=0. Berechnet nacheinander value=value*26+(letter-A). Der uint-Akkumulator läuft mit unchecked, sodass der Überlauf um die 32-Bits gewickelt wird. Ein leerer String und ein String ohne Buchstaben ergeben 0. Sucht nicht nach irgendwelchen Objekten auf der Welt.

```csharp
public string EUO2Inj(InjectionValue easyValue)
        {
            uint value = 0;
            foreach (char c in easyValue.ToString().ToUpperInvariant())
            {
                if (c < 'A' || c > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(c - 'A'));
            }
            return NumberConversions.ToHex(unchecked((int)value));
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `EUO2Inj`.

Ergebnis des externen Befehls: String - hex-String Injection des empfangenen serial.


## Beispiele

### Einzelbuchstabenwert

```vb
# Einzelbuchstabenwert
#
# Dekodiert die Literalnotation EasyUO in der Basis 26 mit A=0.
#
# String – hex-Zeichenfolge Injection des resultierenden serial.

SUB Main()
    # B kodiert die Zahl 1.

    # B kodiert die Zahl 1.
    VAR value = UO.EUO2Inj('B')
    UO.Print(CStr(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- B kodiert die Zahl 1.

### Zeichen, die keine Buchstaben sind

```vb
# Zeichen, die keine Buchstaben sind
#
# Dekodiert die Literalnotation EasyUO in der Basis 26 mit A=0.
#
# String – hex-Zeichenfolge Injection des resultierenden serial.

SUB Main()
    # Der Fall ist nicht wichtig; Der Bindestrich und das Ausrufezeichen werden übersprungen.

    # Der Fall ist nicht wichtig; Der Bindestrich und das Ausrufezeichen werden übersprungen.
    VAR value = UO.EUO2Inj('b-!')
    UO.Print(CStr(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Fall ist nicht wichtig; Der Bindestrich und das Ausrufezeichen werden übersprungen.

### Nulleintrag

```vb
# Nulleintrag
#
# Dekodiert die Literalnotation EasyUO in der Basis 26 mit A=0.
#
# String – hex-Zeichenfolge Injection des resultierenden serial.

SUB Main()
    # A kodiert Null; Das Ergebnis gibt keinen Hinweis auf das gefundene Objekt.

    # A kodiert Null; Das Ergebnis gibt keinen Hinweis auf das gefundene Objekt.
    VAR value = UO.EUO2Inj('A')
    UO.Print(CStr(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- A kodiert Null; Das Ergebnis gibt keinen Hinweis auf das gefundene Objekt.

---

[ru](API-UO-EUO2Inj) · [en](API-UO-EUO2Inj-en) · [uk](API-UO-EUO2Inj-uk) · [de](API-UO-EUO2Inj-de) · [fr](API-UO-EUO2Inj-fr) · [it](API-UO-EUO2Inj-it) · [es](API-UO-EUO2Inj-es) · [zh-tw](API-UO-EUO2Inj-zh-tw) · [ja](API-UO-EUO2Inj-ja) · [ko](API-UO-EUO2Inj-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
