# UO.GetUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest einen gespeicherten Benutzer-static-Datensatz.

## Genaue Syntax

```text
UO.GetUserStatic(id:Any) -> String
```

## Parameter

- `id` — Integer ID, empfangen AddUserStatic; nicht der graphic/type und nicht der serial der Welt.

## Rückgabewert

String – gespeicherter serialisierter Datensatz; unbekannt ID gibt eine leere Zeichenfolge aus.

## Verhalten

- state.UserStatics.TryGetValue gibt die Zeichenfolge zurück, ohne sie zu analysieren. Geometrische Notation - "graphic|x|y|z|hue|map"; Bei alten Texteinträgen kann es sich um einen anderen Text handeln.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. GetUserStatic

Liest einen gespeicherten Benutzer-static-Datensatz.

String – gespeicherter serialisierter Datensatz; unbekannt ID gibt eine leere Zeichenfolge aus.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetUserStatic`.

Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest einen gespeicherten Benutzer-static-Datensatz.
#
# String – gespeicherter serialisierter Datensatz; unbekannt ID gibt eine leere Zeichenfolge aus.

Sub Main()
    # Liest einen gespeicherten Benutzer-static-Datensatz.

    # Liest einen gespeicherten Benutzer-static-Datensatz.
    UO.Print(UO.GetUserStatic(1))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest einen gespeicherten Benutzer-static-Datensatz.

### Explizite Option

```vb
# Explizite Option
#
# Liest einen gespeicherten Benutzer-static-Datensatz.
#
# String – gespeicherter serialisierter Datensatz; unbekannt ID gibt eine leere Zeichenfolge aus.

Sub Main()
    # state.UserStatics.TryGetValue gibt die Zeichenfolge zurück, ohne sie zu analysieren. Geometrische Notation -
    # "graphic|x|y|z|hue|map"; Bei alten Texteinträgen kann es sich um einen anderen Text handeln.

    # state.UserStatics.TryGetValue gibt die Zeichenfolge zurück, ohne sie zu analysieren. Geometrische Notation - "graphic|x|y|z|hue|map"; Bei alten Texteinträgen kann es sich um einen anderen Text handeln.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- state.UserStatics.TryGetValue gibt die Zeichenfolge zurück, ohne sie zu analysieren. Geometrische Notation - "graphic|x|y|z|hue|map"; Bei alten Texteinträgen kann es sich um einen anderen Text handeln.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest einen gespeicherten Benutzer-static-Datensatz.
#
# String – gespeicherter serialisierter Datensatz; unbekannt ID gibt eine leere Zeichenfolge aus.

Sub Main()
    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; getrennt
    # Die Messwerte können verschiedene Zustände anzeigen.

    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.GetUserStatic(records[0][0]))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-GetUserStatic) · [en](API-UO-GetUserStatic-en) · [uk](API-UO-GetUserStatic-uk) · [de](API-UO-GetUserStatic-de) · [fr](API-UO-GetUserStatic-fr) · [it](API-UO-GetUserStatic-it) · [es](API-UO-GetUserStatic-es) · [zh-tw](API-UO-GetUserStatic-zh-tw) · [ja](API-UO-GetUserStatic-ja) · [ko](API-UO-GetUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
