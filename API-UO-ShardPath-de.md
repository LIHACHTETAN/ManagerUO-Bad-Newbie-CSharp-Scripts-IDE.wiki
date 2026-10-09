# UO.ShardPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den Pfad des aktuellen Profils.

## Genaue Syntax

```text
UO.ShardPath() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

String – Text des Feldes bridge.CurrentProfilePath; Ohne verfügbare Daten ist ein leerer String möglich. Dies ist kein Zeichen einer Verbindung und kein numerischer Wert ID.

## Verhalten

- ExecuteClientApiCompatibility gibt bridge.CurrentProfilePath zurück, ohne das Profil oder die Serverauswahl zu ändern.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest den Pfad des aktuellen Profils.

String – Text des Feldes bridge.CurrentProfilePath; Ohne verfügbare Daten ist ein leerer String möglich. Dies ist kein Zeichen einer Verbindung und kein numerischer Wert ID.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest den Pfad des aktuellen Profils.
#
# String – Text des Feldes bridge.CurrentProfilePath; Ohne verfügbare Daten ist ein leerer String möglich.
# Dies ist kein Zeichen einer Verbindung und kein numerischer Wert ID.

Sub Main()
    # Liest den Pfad des aktuellen Profils.

    # Liest den Pfad des aktuellen Profils.
    Dim value = UO.ShardPath()
    UO.Print(value)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den Pfad des aktuellen Profils.

### Explizite Option

```vb
# Explizite Option
#
# Liest den Pfad des aktuellen Profils.
#
# String – Text des Feldes bridge.CurrentProfilePath; Ohne verfügbare Daten ist ein leerer String möglich.
# Dies ist kein Zeichen einer Verbindung und kein numerischer Wert ID.

Sub Main()
    # ExecuteClientApiCompatibility gibt bridge.CurrentProfilePath zurück, ohne die Auswahl zu ändern
    # Profil oder Server.

    # ExecuteClientApiCompatibility gibt bridge.CurrentProfilePath zurück, ohne das Profil oder die Serverauswahl zu ändern.
    Dim value = UO.ShardPath()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteClientApiCompatibility gibt bridge.CurrentProfilePath zurück, ohne das Profil oder die Serverauswahl zu ändern.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest den Pfad des aktuellen Profils.
#
# String – Text des Feldes bridge.CurrentProfilePath; Ohne verfügbare Daten ist ein leerer String möglich.
# Dies ist kein Zeichen einer Verbindung und kein numerischer Wert ID.

Sub Main()
    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; getrennt
    # Die Messwerte können verschiedene Zustände anzeigen.

    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
    Dim before = UO.ShardPath()
    UO.Wait(500)
    Dim after = UO.ShardPath()
    UO.Print(before = after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-ShardPath) · [en](API-UO-ShardPath-en) · [uk](API-UO-ShardPath-uk) · [de](API-UO-ShardPath-de) · [fr](API-UO-ShardPath-fr) · [it](API-UO-ShardPath-it) · [es](API-UO-ShardPath-es) · [zh-tw](API-UO-ShardPath-zh-tw) · [ja](API-UO-ShardPath-ja) · [ko](API-UO-ShardPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
