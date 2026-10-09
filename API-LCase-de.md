# LCase

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Wandelt Buchstaben in Kleinbuchstaben um.

## Genaue Syntax

```text
LCase(value:String) -> String
```

## Parameter

- `value` — Quellzeichenfolge; die ursprüngliche Variable wird nicht verändert.

## Rückgabewert

String – konvertierter Text. Eine leere Zeile bleibt leer. Fallwechsel verwendet invariant Unicode-Regeln; Trim/LTrim/RTrim entfernen Unicode whitespace, wobei Leerzeichen im Text erhalten bleiben.

## Verhalten

- Läuft lokal und greift nicht auf den Spieleserver zu. Die ursprüngliche Zeichenfolge ändert sich nicht: Das Ergebnis muss gespeichert oder weitergegeben werden.
- Linienpositionen und -längen werden in Einheiten von UTF-16 gezählt. Ein Symbol außerhalb von BMP, wie z. B. emoji, nimmt zwei Einheiten ein. Dies ist nicht die Anzahl der Bytes UTF-8.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. Register

Wandelt Buchstaben in Kleinbuchstaben um. Läuft lokal und greift nicht auf den Spieleserver zu. Die ursprüngliche Zeichenfolge ändert sich nicht: Das Ergebnis muss gespeichert oder weitergegeben werden. Linienpositionen und -längen werden in Einheiten von UTF-16 gezählt. Ein Symbol außerhalb von BMP, wie z. B. emoji, nimmt zwei Einheiten ein. Dies ist nicht die Anzahl der Bytes UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Chr", (Func<int, string>)BasicChr));
            metadata.Add(new NativeSubrutineDefinition("LCase", (Func<string, string>)(value => (value ?? string.Empty).ToLowerInvariant())));
            metadata.Add(new NativeSubrutineDefinition("UCase", (Func<string, string>)(value => (value ?? string.Empty).ToUpperInvariant())));
            metadata.Add(new NativeSubrutineDefinition("Trim", (Func<string, string>)(value => (value ?? string.Empty).Trim())));
            metadata.Add(new NativeSubrutineDefinition("LTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimStart())));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `Register`.

Ergebnis des externen Befehls: String – konvertierter Text. Eine leere Zeile bleibt leer. Fallwechsel verwendet invariant Unicode-Regeln; Trim/LTrim/RTrim entfernen Unicode whitespace, wobei Leerzeichen im Text erhalten bleiben.


## Beispiele

### Text konvertieren

```vb
# Text konvertieren
#
# Wandelt Buchstaben in Kleinbuchstaben um.
#
# String – konvertierter Text. Eine leere Zeile bleibt leer. Fallwechsel verwendet invariant
# Unicode-Regeln; Trim/LTrim/RTrim entfernen Unicode whitespace, wobei Leerzeichen im Text
# erhalten bleiben.

SUB Main()
    # value enthält den angezeigten Quelltext.
    # Erwartetes Ergebnis: 'abc'. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur.

    # value enthält den angezeigten Quelltext.
    VAR result = LCase('AbC')
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- value enthält den angezeigten Quelltext.
- Erwartetes Ergebnis: 'abc'. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur.

### Behandeln Sie einen leeren Wert

```vb
# Behandeln Sie einen leeren Wert
#
# Wandelt Buchstaben in Kleinbuchstaben um.
#
# String – konvertierter Text. Eine leere Zeile bleibt leer. Fallwechsel verwendet invariant
# Unicode-Regeln; Trim/LTrim/RTrim entfernen Unicode whitespace, wobei Leerzeichen im Text
# erhalten bleiben.

SUB Main()
    # Eine leere Zeichenfolge ist akzeptabel.
    # Erwartetes Ergebnis: leere Zeichenfolge. result speichert das Ergebnis des Ausdrucks; Print
    # zeigt es nur an.

    # Eine leere Zeichenfolge ist akzeptabel.
    VAR result = LCase('')
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Eine leere Zeichenfolge ist akzeptabel.
- Erwartetes Ergebnis: leere Zeichenfolge. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur an.

### Überprüfen Sie, ohne die ursprüngliche Variable zu ändern

```vb
# Überprüfen Sie, ohne die ursprüngliche Variable zu ändern
#
# Wandelt Buchstaben in Kleinbuchstaben um.
#
# String – konvertierter Text. Eine leere Zeile bleibt leer. Fallwechsel verwendet invariant
# Unicode-Regeln; Trim/LTrim/RTrim entfernen Unicode whitespace, wobei Leerzeichen im Text
# erhalten bleiben.

SUB Main()
    # Das Funktionsergebnis wird mit der erwarteten Zeichenfolge einschließlich aller verbleibenden
    # Leerzeichen verglichen.
    # Erwartetes Ergebnis: 1. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur an.

    # Das Funktionsergebnis wird mit der erwarteten Zeichenfolge einschließlich aller verbleibenden Leerzeichen verglichen.
    VAR result = LCase('AbC') = 'abc'
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Funktionsergebnis wird mit der erwarteten Zeichenfolge einschließlich aller verbleibenden Leerzeichen verglichen.
- Erwartetes Ergebnis: 1. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur an.

---

[ru](API-LCase) · [en](API-LCase-en) · [uk](API-LCase-uk) · [de](API-LCase-de) · [fr](API-LCase-fr) · [it](API-LCase-it) · [es](API-LCase-es) · [zh-tw](API-LCase-zh-tw) · [ja](API-LCase-ja) · [ko](API-LCase-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
