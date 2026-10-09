# Replace

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ersetzt alle exakten Vorkommen einer Teilzeichenfolge.

## Genaue Syntax

```text
Replace(value:String, search:String, replacement:String) -> String
```

## Parameter

- `value` — Quelltext.
- `search` — Der gesuchte nicht leere Text; Fall berücksichtigt wird. Ein leeres search behält die ursprüngliche Zeichenfolge bei.
- `replacement` — Ersatztext; Eine leere Zeichenfolge entfernt Übereinstimmungen.

## Rückgabewert

String – Volltext nach Ersetzungen; Wenn es keine Übereinstimmungen gibt, die ursprüngliche Zeichenfolge. Der Text wird zurückgegeben, nicht die Anzahl der Ersetzungen. Neue Übereinstimmungen innerhalb von replacement werden nicht erneut ersetzt.

## Verhalten

- Läuft lokal und greift nicht auf den Spieleserver zu. Die ursprüngliche Zeichenfolge ändert sich nicht: Das Ergebnis muss gespeichert oder weitergegeben werden.
- Linienpositionen und -längen werden in Einheiten von UTF-16 gezählt. Ein Symbol außerhalb von BMP, wie z. B. emoji, nimmt zwei Einheiten ein. Dies ist nicht die Anzahl der Bytes UTF-8.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. BasicReplace

Ersetzt alle exakten Vorkommen einer Teilzeichenfolge. Läuft lokal und greift nicht auf den Spieleserver zu. Die ursprüngliche Zeichenfolge ändert sich nicht: Das Ergebnis muss gespeichert oder weitergegeben werden. Linienpositionen und -längen werden in Einheiten von UTF-16 gezählt. Ein Symbol außerhalb von BMP, wie z. B. emoji, nimmt zwei Einheiten ein. Dies ist nicht die Anzahl der Bytes UTF-8.

```csharp
private static string BasicReplace(string value, string search, string replacement)
            => string.IsNullOrEmpty(search) ? value ?? string.Empty
                : (value ?? string.Empty).Replace(search, replacement ?? string.Empty);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; Funktion `BasicReplace`.

Ergebnis des externen Befehls: String – Volltext nach Ersetzungen; Wenn es keine Übereinstimmungen gibt, die ursprüngliche Zeichenfolge. Der Text wird zurückgegeben, nicht die Anzahl der Ersetzungen. Neue Übereinstimmungen innerhalb von replacement werden nicht erneut ersetzt.


## Beispiele

### Ersetzen Sie die Trennzeichen

```vb
# Ersetzen Sie die Trennzeichen
#
# Ersetzt alle exakten Vorkommen einer Teilzeichenfolge.
#
# String – Volltext nach Ersetzungen; Wenn es keine Übereinstimmungen gibt, die ursprüngliche
# Zeichenfolge. Der Text wird zurückgegeben, nicht die Anzahl der Ersetzungen. Neue
# Übereinstimmungen innerhalb von replacement werden nicht erneut ersetzt.

SUB Main()
    # value – Liste; search=","; replacement=";".
    # Erwartetes Ergebnis: Zeichenfolge a;b;c. result speichert das Ergebnis des Ausdrucks; Print
    # zeigt es nur an.

    # value – Liste; search=","; replacement=";".
    VAR result = Replace('a,b,c', ',', ';')
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- value – Liste; search=","; replacement=";".
- Erwartetes Ergebnis: Zeichenfolge a;b;c. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur an.

### Leerzeichen entfernen

```vb
# Leerzeichen entfernen
#
# Ersetzt alle exakten Vorkommen einer Teilzeichenfolge.
#
# String – Volltext nach Ersetzungen; Wenn es keine Übereinstimmungen gibt, die ursprüngliche
# Zeichenfolge. Der Text wird zurückgegeben, nicht die Anzahl der Ersetzungen. Neue
# Übereinstimmungen innerhalb von replacement werden nicht erneut ersetzt.

SUB Main()
    # Jedes normale Leerzeichen wird durch eine leere Zeichenfolge ersetzt.
    # Erwartetes Ergebnis: Zeichenfolge abc. result speichert das Ergebnis des Ausdrucks; Print
    # zeigt es nur.

    # Jedes normale Leerzeichen wird durch eine leere Zeichenfolge ersetzt.
    VAR result = Replace('a b c', ' ', '')
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Jedes normale Leerzeichen wird durch eine leere Zeichenfolge ersetzt.
- Erwartetes Ergebnis: Zeichenfolge abc. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur.

### Die leere Suche ist sicher

```vb
# Die leere Suche ist sicher
#
# Ersetzt alle exakten Vorkommen einer Teilzeichenfolge.
#
# String – Volltext nach Ersetzungen; Wenn es keine Übereinstimmungen gibt, die ursprüngliche
# Zeichenfolge. Der Text wird zurückgegeben, nicht die Anzahl der Ersetzungen. Neue
# Übereinstimmungen innerhalb von replacement werden nicht erneut ersetzt.

SUB Main()
    # Ein leeres search fügt kein x zwischen Zeichen ein.
    # Erwartetes Ergebnis: Zeichenfolge abc. result speichert das Ergebnis des Ausdrucks; Print
    # zeigt es nur.

    # Ein leeres search fügt kein x zwischen Zeichen ein.
    VAR result = Replace('abc', '', 'x')
    UO.Print(CStr(result))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein leeres search fügt kein x zwischen Zeichen ein.
- Erwartetes Ergebnis: Zeichenfolge abc. result speichert das Ergebnis des Ausdrucks; Print zeigt es nur.

---

[ru](API-Replace) · [en](API-Replace-en) · [uk](API-Replace-uk) · [de](API-Replace-de) · [fr](API-Replace-fr) · [it](API-Replace-it) · [es](API-Replace-es) · [zh-tw](API-Replace-zh-tw) · [ja](API-Replace-ja) · [ko](API-Replace-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
