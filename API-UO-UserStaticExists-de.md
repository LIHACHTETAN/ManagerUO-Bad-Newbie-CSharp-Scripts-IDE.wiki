# UO.UserStaticExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Prüft, ob ID in den Benutzerdatensätzen static vorhanden ist.

## Genaue Syntax

```text
UO.UserStaticExists(id:Any) -> Integer
```

## Parameter

- `id` — Integer ID AddUserStatic; nicht graphic/type und nicht serial.

## Rückgabewert

Integer Boolean: 1 – der Schlüssel ist in state.UserStatics, 0 – fehlt.

## Verhalten

- Im runtime-Wörterbuch wird nur ContainsKey geprüft. Die Sichtbarkeit eines Objekts auf der Karte, die erfolgreiche Erstellung eines bridge-Objekts und die Serverwelt werden nicht überprüft.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. UserStaticExists

Prüft, ob ID in den Benutzerdatensätzen static vorhanden ist.

Integer Boolean: 1 – der Schlüssel ist in state.UserStatics, 0 – fehlt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `UserStaticExists`.

Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Prüft, ob ID in den Benutzerdatensätzen static vorhanden ist.
#
# Integer Boolean: 1 – der Schlüssel ist in state.UserStatics, 0 – fehlt.

Sub Main()
    # Prüft, ob ID in den Benutzerdatensätzen static vorhanden ist.

    # Prüft, ob ID in den Benutzerdatensätzen static vorhanden ist.
    UO.Print(UO.UserStaticExists(1))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Prüft, ob ID in den Benutzerdatensätzen static vorhanden ist.

### Explizite Option

```vb
# Explizite Option
#
# Prüft, ob ID in den Benutzerdatensätzen static vorhanden ist.
#
# Integer Boolean: 1 – der Schlüssel ist in state.UserStatics, 0 – fehlt.

Sub Main()
    # Im runtime-Wörterbuch wird nur ContainsKey geprüft. Objektsichtbarkeit auf der Karte, erfolgreich
    # bridge Objekterstellung und Serverwelt werden nicht überprüft.

    # Im runtime-Wörterbuch wird nur ContainsKey geprüft. Die Sichtbarkeit eines Objekts auf der Karte, die erfolgreiche Erstellung eines bridge-Objekts und die Serverwelt werden nicht überprüft.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Im runtime-Wörterbuch wird nur ContainsKey geprüft. Die Sichtbarkeit eines Objekts auf der Karte, die erfolgreiche Erstellung eines bridge-Objekts und die Serverwelt werden nicht überprüft.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Prüft, ob ID in den Benutzerdatensätzen static vorhanden ist.
#
# Integer Boolean: 1 – der Schlüssel ist in state.UserStatics, 0 – fehlt.

Sub Main()
    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; getrennt
    # Die Messwerte können verschiedene Zustände anzeigen.

    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.UserStaticExists(records[0][0]))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-UserStaticExists) · [en](API-UO-UserStaticExists-en) · [uk](API-UO-UserStaticExists-uk) · [de](API-UO-UserStaticExists-de) · [fr](API-UO-UserStaticExists-fr) · [it](API-UO-UserStaticExists-it) · [es](API-UO-UserStaticExists-es) · [zh-tw](API-UO-UserStaticExists-zh-tw) · [ja](API-UO-UserStaticExists-ja) · [ko](API-UO-UserStaticExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
