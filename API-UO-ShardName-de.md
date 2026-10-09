# UO.ShardName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den Shard-Namen.

## Genaue Syntax

```text
UO.ShardName() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

String – Text des Feldes bridge.ShardName; Ohne verfügbare Daten ist ein leerer String möglich. Dies ist kein Zeichen einer Verbindung und kein numerischer Wert ID.

## Verhalten

- ExecuteClientApiCompatibility gibt bridge.ShardName zurück, ohne das Profil oder die Serverauswahl zu ändern.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest den Shard-Namen.

String – Text des Feldes bridge.ShardName; Ohne verfügbare Daten ist ein leerer String möglich. Dies ist kein Zeichen einer Verbindung und kein numerischer Wert ID.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest den Shard-Namen.
#
# String – Text des Feldes bridge.ShardName; Ohne verfügbare Daten ist ein leerer String möglich. Das ist nicht der Fall
# Verbindungszeichen und nicht numerisch ID.

Sub Main()
    # Liest den Shard-Namen.

    # Liest den Shard-Namen.
    Dim value = UO.ShardName()
    UO.Print(value)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den Shard-Namen.

### Explizite Option

```vb
# Explizite Option
#
# Liest den Shard-Namen.
#
# String – Text des Feldes bridge.ShardName; Ohne verfügbare Daten ist ein leerer String möglich. Das ist nicht der Fall
# Verbindungszeichen und nicht numerisch ID.

Sub Main()
    # ExecuteClientApiCompatibility gibt bridge.ShardName zurück, ohne die Profilauswahl zu ändern oder
    # Server.

    # ExecuteClientApiCompatibility gibt bridge.ShardName zurück, ohne das Profil oder die Serverauswahl zu ändern.
    Dim value = UO.ShardName()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteClientApiCompatibility gibt bridge.ShardName zurück, ohne das Profil oder die Serverauswahl zu ändern.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest den Shard-Namen.
#
# String – Text des Feldes bridge.ShardName; Ohne verfügbare Daten ist ein leerer String möglich. Das ist nicht der Fall
# Verbindungszeichen und nicht numerisch ID.

Sub Main()
    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; getrennt
    # Die Messwerte können verschiedene Zustände anzeigen.

    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
    Dim before = UO.ShardName()
    UO.Wait(500)
    Dim after = UO.ShardName()
    UO.Print(before = after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-ShardName) · [en](API-UO-ShardName-en) · [uk](API-UO-ShardName-uk) · [de](API-UO-ShardName-de) · [fr](API-UO-ShardName-fr) · [it](API-UO-ShardName-it) · [es](API-UO-ShardName-es) · [zh-tw](API-UO-ShardName-zh-tw) · [ja](API-UO-ShardName-ja) · [ko](API-UO-ShardName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
