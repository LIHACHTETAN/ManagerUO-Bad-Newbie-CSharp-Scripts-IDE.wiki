# UO.EUO2ID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Dekodiert die Literalnotation EasyUO in der Basis 26 mit A=0.

## Genaue Syntax

```text
UO.EUO2ID(EUO:Any) -> Any
```

## Parameter

- `EUO` — Zeichenfolge/Wert EasyUO. Buchstaben werden in Großbuchstaben umgewandelt; Nicht-Buchstabenzeichen werden übersprungen.

## Rückgabewert

Integer – empfangener numerischer 32-Bit-Wert; Dies ist keine hex-Zeichenfolge.

## Verhalten

- Berechnet nacheinander value=value*26+(letter-A). Der uint-Akkumulator läuft mit unchecked, sodass der Überlauf die 32-Bits umschließt. Ein leerer String und ein String ohne Buchstaben ergeben 0. Sucht nicht nach irgendwelchen Objekten auf der Welt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Dekodiert die Buchstabennotation EasyUO zur Basis 26 mit A=0. Berechnet nacheinander value=value*26+(letter-A). Der uint-Akkumulator läuft mit unchecked, sodass der Überlauf um die 32-Bits gewickelt wird. Ein leerer String und ein String ohne Buchstaben ergeben 0. Sucht nicht nach irgendwelchen Objekten auf der Welt.

```csharp
case "euo2id":
                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. DecodeEasyUoId

Die `DecodeEasyUoId`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
private static int DecodeEasyUoId(string easyValue)
        {
            uint value = 0;
            foreach (char character in (easyValue ?? string.Empty).ToUpperInvariant())
            {
                if (character < 'A' || character > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(character - 'A'));
            }
            return unchecked((int)value);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `DecodeEasyUoId`.

Ergebnis des externen Befehls: Integer – der resultierende numerische 32-Bit-Wert; Dies ist keine hex-Zeichenfolge.


## Beispiele

### Einzelbuchstabenwert

```vb
# Einzelbuchstabenwert
#
# Dekodiert die Literalnotation EasyUO in der Basis 26 mit A=0.
#
# Integer – empfangener numerischer 32-Bit-Wert; Dies ist keine hex-Zeichenfolge.

SUB Main()
    # B kodiert die Zahl 1.

    # B kodiert die Zahl 1.
    VAR value = UO.EUO2ID('B')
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
# Integer – empfangener numerischer 32-Bit-Wert; Dies ist keine hex-Zeichenfolge.

SUB Main()
    # Der Fall ist nicht wichtig; Der Bindestrich und das Ausrufezeichen werden übersprungen.

    # Der Fall ist nicht wichtig; Der Bindestrich und das Ausrufezeichen werden übersprungen.
    VAR value = UO.EUO2ID('b-!')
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
# Integer – empfangener numerischer 32-Bit-Wert; Dies ist keine hex-Zeichenfolge.

SUB Main()
    # A kodiert Null; Das Ergebnis gibt keinen Hinweis auf das gefundene Objekt.

    # A kodiert Null; Das Ergebnis gibt keinen Hinweis auf das gefundene Objekt.
    VAR value = UO.EUO2ID('A')
    UO.Print(CStr(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- A kodiert Null; Das Ergebnis gibt keinen Hinweis auf das gefundene Objekt.

---

[ru](API-UO-EUO2ID) · [en](API-UO-EUO2ID-en) · [uk](API-UO-EUO2ID-uk) · [de](API-UO-EUO2ID-de) · [fr](API-UO-EUO2ID-fr) · [it](API-UO-EUO2ID-it) · [es](API-UO-EUO2ID-es) · [zh-tw](API-UO-EUO2ID-zh-tw) · [ja](API-UO-EUO2ID-ja) · [ko](API-UO-EUO2ID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
