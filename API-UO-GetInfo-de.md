# UO.GetInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt den Zeichennamen nur für den genauen Selektor character zurück.

## Genaue Syntax

```text
UO.GetInfo(arg:String) -> String
```

## Parameter

- `arg` — String. Der genaue Wert, bei dem die Groß-/Kleinschreibung beachtet wird, character ruft GetName("self") auf; Alle anderen Werte werden nicht erkannt.

## Rückgabewert

String – der Name deines Charakters für character; Zeichenfolgenliteral UNKNOWN für alle anderen Argumente. Wenn kein Zeichen vorhanden ist, ist der Name möglicherweise leer.

## Verhalten

- Beim StringComparison.Ordinal-Vergleich wird die Groß-/Kleinschreibung beachtet. Nur der Selektor character wird unterstützt. Der Befehl stellt keine Netzwerkanfragen: Er liest den Namen aus dem lokalen Zeichenmodell. Fenster FillInfoWindow wird separat gesteuert.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetInfo

Gibt den Zeichennamen nur für den genauen Selektor character zurück. Beim Vergleich StringComparison.Ordinal wird die Groß-/Kleinschreibung beachtet. Es wird nur der character-Selektor unterstützt. Der Befehl stellt keine Netzwerkanfragen: Er liest den Namen aus dem lokalen Zeichenmodell. Das FillInfoWindow-Fenster wird separat gesteuert.

```csharp
private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");

            return "UNKNOWN";
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetInfo`.

Ergebnis des externen Befehls: String – der Name deines Charakters für character; Zeichenfolgenliteral UNKNOWN für alle anderen Argumente. Wenn kein Zeichen vorhanden ist, ist der Name möglicherweise leer.


## Beispiele

### Charaktername

```vb
# Charaktername
#
# Gibt den Zeichennamen nur für den genauen Selektor character zurück.
#
# String – der Name deines Charakters für character; Zeichenfolgenliteral UNKNOWN für alle
# anderen Argumente. Wenn kein Zeichen vorhanden ist, ist der Name möglicherweise leer.

SUB Main()
    # Das genaue Literal character lautet self.

    # Das genaue Literal character lautet self.
    VAR name = UO.GetInfo('character')
    UO.Print(name)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das genaue Literal character lautet self.

### Anderes Register

```vb
# Anderes Register
#
# Gibt den Zeichennamen nur für den genauen Selektor character zurück.
#
# String – der Name deines Charakters für character; Zeichenfolgenliteral UNKNOWN für alle
# anderen Argumente. Wenn kein Zeichen vorhanden ist, ist der Name möglicherweise leer.

SUB Main()
    # Character stimmt nicht überein und gibt UNKNOWN zurück.

    # Character stimmt nicht überein und gibt UNKNOWN zurück.
    VAR value = UO.GetInfo('Character')
    UO.Print(value)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Character stimmt nicht überein und gibt UNKNOWN zurück.

### Unbekannter Selektor

```vb
# Unbekannter Selektor
#
# Gibt den Zeichennamen nur für den genauen Selektor character zurück.
#
# String – der Name deines Charakters für character; Zeichenfolgenliteral UNKNOWN für alle
# anderen Argumente. Wenn kein Zeichen vorhanden ist, ist der Name möglicherweise leer.

SUB Main()
    # profile wird von dieser Implementierung nicht unterstützt.

    # profile wird von dieser Implementierung nicht unterstützt.
    VAR value = UO.GetInfo('profile')
    UO.Print(value)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- profile wird von dieser Implementierung nicht unterstützt.

---

[ru](API-UO-GetInfo) · [en](API-UO-GetInfo-en) · [uk](API-UO-GetInfo-uk) · [de](API-UO-GetInfo-de) · [fr](API-UO-GetInfo-fr) · [it](API-UO-GetInfo-it) · [es](API-UO-GetInfo-es) · [zh-tw](API-UO-GetInfo-zh-tw) · [ja](API-UO-GetInfo-ja) · [ko](API-UO-GetInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
