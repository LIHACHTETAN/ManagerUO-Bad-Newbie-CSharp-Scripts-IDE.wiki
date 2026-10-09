# UO.GetUserCodepage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen.

## Genaue Syntax

```text
UO.GetUserCodepage() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer - Encoding.Default.CodePage des aktuellen Prozesses. Dies ist die .NET-Kodierung, nicht die ausgewählte UO-Sprachkodierung.

## Verhalten

- Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen. Der Wert hängt von der Umgebung ab .NET; es kann nicht als garantiert angesehen werden Windows ANSI.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. GetUserCodepage

Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen.

Integer - Encoding.Default.CodePage des aktuellen Prozesses. Dies ist die .NET-Kodierung, nicht die ausgewählte UO-Sprachkodierung.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetUserCodepage`.

Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen.
#
# Integer - Encoding.Default.CodePage des aktuellen Prozesses. Dies ist die .NET-Kodierung, nicht die gewählte
# Sprachkodierung UO.

Sub Main()
    # Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen.

    # Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen.
    UO.Print(UO.GetUserCodepage())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen.

### Explizite Option

```vb
# Explizite Option
#
# Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen.
#
# Integer - Encoding.Default.CodePage des aktuellen Prozesses. Dies ist die .NET-Kodierung, nicht die gewählte
# Sprachkodierung UO.

Sub Main()
    # Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen. Der Wert hängt von der Umgebung ab
    # .NET; es kann nicht als garantiert betrachtet werden Windows ANSI.

    # Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen. Der Wert hängt von der Umgebung ab .NET; es kann nicht als garantiert angesehen werden Windows ANSI.
    Dim codepage = UO.GetUserCodepage()
    If codepage = 65001 Then
        UO.Print("UTF-8")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen. Der Wert hängt von der Umgebung ab .NET; es kann nicht als garantiert angesehen werden Windows ANSI.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen.
#
# Integer - Encoding.Default.CodePage des aktuellen Prozesses. Dies ist die .NET-Kodierung, nicht die gewählte
# Sprachkodierung UO.

Sub Main()
    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; getrennt
    # Die Messwerte können verschiedene Zustände anzeigen.

    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
    Dim before = UO.GetUserCodepage()
    UO.Wait(500)
    Dim after = UO.GetUserCodepage()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-GetUserCodepage) · [en](API-UO-GetUserCodepage-en) · [uk](API-UO-GetUserCodepage-uk) · [de](API-UO-GetUserCodepage-de) · [fr](API-UO-GetUserCodepage-fr) · [it](API-UO-GetUserCodepage-it) · [es](API-UO-GetUserCodepage-es) · [zh-tw](API-UO-GetUserCodepage-zh-tw) · [ja](API-UO-GetUserCodepage-ja) · [ko](API-UO-GetUserCodepage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
