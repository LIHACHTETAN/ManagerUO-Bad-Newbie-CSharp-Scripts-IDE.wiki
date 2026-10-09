# UO.SetMulPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Speichert die Pfadzeichenfolge mulPath bis runtime.

## Genaue Syntax

```text
UO.SetMulPath(pathValue:Any) -> Unit
```

## Parameter

- `pathValue` — Text über ToString; als übermittelt gespeichert.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Weist mulPath = ToString oder eine leere Zeichenfolge zu. Die Datei wird nicht geöffnet, Kartendaten werden nicht neu geladen und die Pfadverfügbarkeit wird von dieser Funktion nicht überprüft.
- Dies ist der compatibility-Speicher des aktuellen runtime. Es gibt keine Verbraucher im Projekt private mulPath/showZ; Durch die Änderung wird weder der assets zurückgesetzt noch die Höhenanzeige geändert.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. SetMulPath

Speichert die Pfadzeichenfolge mulPath bis runtime.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SetMulPath`.

Dies ist der compatibility-Speicher des aktuellen runtime. Es gibt keine Verbraucher im Projekt private mulPath/showZ; Durch die Änderung wird weder der assets zurückgesetzt noch die Höhenanzeige geändert.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Speichert die Pfadzeichenfolge mulPath bis runtime.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Speichert die Pfadzeichenfolge mulPath bis runtime.

    # Speichert die Pfadzeichenfolge mulPath bis runtime.
    UO.SetMulPath("C:\Ultima Online")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Speichert die Pfadzeichenfolge mulPath bis runtime.

### Explizite Option

```vb
# Explizite Option
#
# Speichert die Pfadzeichenfolge mulPath bis runtime.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Weist mulPath = ToString oder eine leere Zeichenfolge zu. Die Datei öffnet sich nicht, die Kartendaten auch nicht
    # werden neu gestartet und die Pfadverfügbarkeit wird von dieser Funktion nicht überprüft.

    # Weist mulPath = ToString oder eine leere Zeichenfolge zu. Die Datei wird nicht geöffnet, Kartendaten werden nicht neu geladen und die Pfadverfügbarkeit wird von dieser Funktion nicht überprüft.
    UO.SetMulPath("")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Weist mulPath = ToString oder eine leere Zeichenfolge zu. Die Datei wird nicht geöffnet, Kartendaten werden nicht neu geladen und die Pfadverfügbarkeit wird von dieser Funktion nicht überprüft.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Speichert die Pfadzeichenfolge mulPath bis runtime.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Dies ist der compatibility-Speicher des aktuellen runtime. Im Projekt private gibt es keine Verbraucher
    # mulPath/showZ; Durch die Änderung wird weder der assets zurückgesetzt noch die Höhenanzeige geändert.

    # Dies ist der compatibility-Speicher des aktuellen runtime. Es gibt keine Verbraucher im Projekt private mulPath/showZ; Durch die Änderung wird weder der assets zurückgesetzt noch die Höhenanzeige geändert.
    ApplyValue("C:\Ultima Online")
End Sub

Sub ApplyValue(value)
    # value wird ohne Wimmelbildsuche übertragen
    UO.SetMulPath(value)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Dies ist der compatibility-Speicher des aktuellen runtime. Es gibt keine Verbraucher im Projekt private mulPath/showZ; Durch die Änderung wird weder der assets zurückgesetzt noch die Höhenanzeige geändert.

---

[ru](API-UO-SetMulPath) · [en](API-UO-SetMulPath-en) · [uk](API-UO-SetMulPath-uk) · [de](API-UO-SetMulPath-de) · [fr](API-UO-SetMulPath-fr) · [it](API-UO-SetMulPath-it) · [es](API-UO-SetMulPath-es) · [zh-tw](API-UO-SetMulPath-zh-tw) · [ja](API-UO-SetMulPath-ja) · [ko](API-UO-SetMulPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
