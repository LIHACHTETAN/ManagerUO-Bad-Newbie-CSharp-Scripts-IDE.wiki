# UO.ProfileName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den Namen des aktuellen Profils.

## Genaue Syntax

```text
UO.ProfileName() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

String – Text des Feldes bridge.ProfileName; Ohne verfügbare Daten ist ein leerer String möglich. Dies ist kein Zeichen einer Verbindung und kein numerischer Wert ID.

## Verhalten

- ExecuteClientApiCompatibility gibt bridge.ProfileName zurück, ohne das Profil oder die Serverauswahl zu ändern.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest den Namen des aktuellen Profils.

String – Text des Feldes bridge.ProfileName; Ohne verfügbare Daten ist ein leerer String möglich. Dies ist kein Zeichen einer Verbindung und kein numerischer Wert ID.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest den Namen des aktuellen Profils.
#
# String – Text des Feldes bridge.ProfileName; Ohne verfügbare Daten ist ein leerer String möglich. Das ist nicht der Fall
# Verbindungszeichen und nicht numerisch ID.

Sub Main()
    # Liest den Namen des aktuellen Profils.

    # Liest den Namen des aktuellen Profils.
    Dim value = UO.ProfileName()
    UO.Print(value)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den Namen des aktuellen Profils.

### Explizite Option

```vb
# Explizite Option
#
# Liest den Namen des aktuellen Profils.
#
# String – Text des Feldes bridge.ProfileName; Ohne verfügbare Daten ist ein leerer String möglich. Das ist nicht der Fall
# Verbindungszeichen und nicht numerisch ID.

Sub Main()
    # ExecuteClientApiCompatibility gibt bridge.ProfileName zurück, ohne die Profilauswahl zu ändern oder
    # Server.

    # ExecuteClientApiCompatibility gibt bridge.ProfileName zurück, ohne das Profil oder die Serverauswahl zu ändern.
    Dim value = UO.ProfileName()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteClientApiCompatibility gibt bridge.ProfileName zurück, ohne das Profil oder die Serverauswahl zu ändern.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest den Namen des aktuellen Profils.
#
# String – Text des Feldes bridge.ProfileName; Ohne verfügbare Daten ist ein leerer String möglich. Das ist nicht der Fall
# Verbindungszeichen und nicht numerisch ID.

Sub Main()
    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; getrennt
    # Die Messwerte können verschiedene Zustände anzeigen.

    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
    Dim before = UO.ProfileName()
    UO.Wait(500)
    Dim after = UO.ProfileName()
    UO.Print(before = after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-ProfileName) · [en](API-UO-ProfileName-en) · [uk](API-UO-ProfileName-uk) · [de](API-UO-ProfileName-de) · [fr](API-UO-ProfileName-fr) · [it](API-UO-ProfileName-it) · [es](API-UO-ProfileName-es) · [zh-tw](API-UO-ProfileName-zh-tw) · [ja](API-UO-ProfileName-ja) · [ko](API-UO-ProfileName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
