# UO.GetUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest state.UserStatics.

## Genaue Syntax

```text
UO.GetUserStatics() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Array Zeilen [id, serializedText], sortiert nach id. Jeder id - Integer, serializedText - String; Ein leeres Wörterbuch ergibt ein leeres Array.

## Verhalten

- Liest state.UserStatics. Die geometrische Notation wird als "graphic|x|y|z|hue|map" gespeichert; Ältere AddUserStatic-Texteinträge können ein anderes Format haben. Dabei handelt es sich um lokale Benutzereinträge, nicht nur um statische Karten.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. GetUserStatics

Liest state.UserStatics.

Array Zeilen [id, serializedText], sortiert nach id. Jeder id - Integer, serializedText - String; Ein leeres Wörterbuch ergibt ein leeres Array.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetUserStatics`.

Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest state.UserStatics.
#
# Array Zeilen [id, serializedText], sortiert nach id. Jeder id - Integer, serializedText -
# String; Ein leeres Wörterbuch ergibt ein leeres Array.

Sub Main()
    # Liest state.UserStatics.

    # Liest state.UserStatics.
    Dim records = UO.GetUserStatics()
    UO.Print(UO.GetArrayLength(records))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest state.UserStatics.

### Explizite Option

```vb
# Explizite Option
#
# Liest state.UserStatics.
#
# Array Zeilen [id, serializedText], sortiert nach id. Jeder id - Integer, serializedText -
# String; Ein leeres Wörterbuch ergibt ein leeres Array.

Sub Main()
    # Liest state.UserStatics. Die geometrische Notation wird als "graphic|x|y|z|hue|map" gespeichert; alt
    # AddUserStatic Texteinträge können ein anderes Format haben. Dies sind lokale Benutzer
    # Datensätze, nicht alle statischen Karten.

    # Liest state.UserStatics. Die geometrische Notation wird als "graphic|x|y|z|hue|map" gespeichert; Ältere AddUserStatic-Texteinträge können ein anderes Format haben. Dabei handelt es sich um lokale Benutzereinträge, nicht nur um statische Karten.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(records[0][0])
        UO.Print(records[0][1])
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest state.UserStatics. Die geometrische Notation wird als "graphic|x|y|z|hue|map" gespeichert; Ältere AddUserStatic-Texteinträge können ein anderes Format haben. Dabei handelt es sich um lokale Benutzereinträge, nicht nur um statische Karten.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest state.UserStatics.
#
# Array Zeilen [id, serializedText], sortiert nach id. Jeder id - Integer, serializedText -
# String; Ein leeres Wörterbuch ergibt ein leeres Array.

Sub Main()
    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; getrennt
    # Die Messwerte können verschiedene Zustände anzeigen.

    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
    Dim before = UO.GetUserStatics()
    UO.Wait(500)
    Dim after = UO.GetUserStatics()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-GetUserStatics) · [en](API-UO-GetUserStatics-en) · [uk](API-UO-GetUserStatics-uk) · [de](API-UO-GetUserStatics-de) · [fr](API-UO-GetUserStatics-fr) · [it](API-UO-GetUserStatics-it) · [es](API-UO-GetUserStatics-es) · [zh-tw](API-UO-GetUserStatics-zh-tw) · [ja](API-UO-GetUserStatics-ja) · [ko](API-UO-GetUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
