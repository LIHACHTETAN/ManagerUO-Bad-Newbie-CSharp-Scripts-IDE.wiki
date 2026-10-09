# UO.GlobalChatJoinChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert den Zugang zum globalen Chat-Kanal an.

## Genaue Syntax

```text
UO.GlobalChatJoinChannel(ChName:Any) -> Unit
```

## Parameter

- `ChName` — Text über ToString; als übermittelt gespeichert.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Sendet Send_ChatJoinCommand mit dem übergebenen Kanalnamen. Das Vorhandensein eines Kanals und die Berechtigung zum Betreten werden vom Server bestimmt. Der Name des lokal aktiven Kanals wird separat gelesen.
- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Fordert den Zugang zum globalen Chat-Kanal an.

Sendet Send_ChatJoinCommand mit dem übergebenen Kanalnamen. Das Vorhandensein eines Kanals und die Berechtigung zum Betreten werden vom Server bestimmt. Der Name des lokal aktiven Kanals wird separat gelesen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GlobalChatJoin

Sendet Send_ChatJoinCommand mit dem übergebenen Kanalnamen. Das Vorhandensein eines Kanals und die Berechtigung zum Betreten werden vom Server bestimmt. Der Name des lokal aktiven Kanals wird separat gelesen.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GlobalChatJoin`.

Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert den Zugang zum globalen Chat-Kanal an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fordert den Zugang zum globalen Chat-Kanal an.

    # Fordert den Zugang zum globalen Chat-Kanal an.
    UO.GlobalChatJoinChannel("General")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert den Zugang zum globalen Chat-Kanal an.

### Explizite Option

```vb
# Explizite Option
#
# Fordert den Zugang zum globalen Chat-Kanal an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Sendet Send_ChatJoinCommand mit dem übergebenen Kanalnamen. Kanalverfügbarkeit und Zugangsberechtigung
    # definiert den Server. Der Name des lokal aktiven Kanals wird separat gelesen.

    # Sendet Send_ChatJoinCommand mit dem übergebenen Kanalnamen. Das Vorhandensein eines Kanals und die Berechtigung zum Betreten werden vom Server bestimmt. Der Name des lokal aktiven Kanals wird separat gelesen.
    Dim message = "General"
    If UO.IsOnline() Then
        UO.GlobalChatJoinChannel(message)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Sendet Send_ChatJoinCommand mit dem übergebenen Kanalnamen. Das Vorhandensein eines Kanals und die Berechtigung zum Betreten werden vom Server bestimmt. Der Name des lokal aktiven Kanals wird separat gelesen.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert den Zugang zum globalen Chat-Kanal an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Integriertes Warten
    # keine Bestätigung.

    # Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.
    SendText("General")
End Sub

Sub SendText(message)
    # Das Beispiel überspringt hier die Leerzeile, nicht API
    If Len(message) > 0 Then
        UO.GlobalChatJoinChannel(message)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

---

[ru](API-UO-GlobalChatJoinChannel) · [en](API-UO-GlobalChatJoinChannel-en) · [uk](API-UO-GlobalChatJoinChannel-uk) · [de](API-UO-GlobalChatJoinChannel-de) · [fr](API-UO-GlobalChatJoinChannel-fr) · [it](API-UO-GlobalChatJoinChannel-it) · [es](API-UO-GlobalChatJoinChannel-es) · [zh-tw](API-UO-GlobalChatJoinChannel-zh-tw) · [ja](API-UO-GlobalChatJoinChannel-ja) · [ko](API-UO-GlobalChatJoinChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
