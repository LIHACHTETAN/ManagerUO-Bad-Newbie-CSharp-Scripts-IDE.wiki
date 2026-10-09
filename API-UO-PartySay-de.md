# UO.PartySay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sendet eine Nachricht an die gesamte Gruppe.

## Genaue Syntax

```text
UO.PartySay(Msg:Any) -> Unit
```

## Parameter

- `Msg` — Text über ToString; als übermittelt gespeichert.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Ruft GameActions.SayParty(text, 0) auf. Null serial bedeutet Gruppennachricht; Gruppenzusammensetzung und Zustellung werden vom Server bestimmt.
- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Sendet eine Nachricht an die gesamte Gruppe.

Ruft GameActions.SayParty(text, 0) auf. Null serial bedeutet Gruppennachricht; Gruppenzusammensetzung und Zustellung werden vom Server bestimmt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. PartySay

Ruft GameActions.SayParty(text, 0) auf. Null serial bedeutet Gruppennachricht; Gruppenzusammensetzung und Zustellung werden vom Server bestimmt.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `PartySay`.

Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Sendet eine Nachricht an die gesamte Gruppe.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Sendet eine Nachricht an die gesamte Gruppe.

    # Sendet eine Nachricht an die gesamte Gruppe.
    UO.PartySay("Ready")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Sendet eine Nachricht an die gesamte Gruppe.

### Explizite Option

```vb
# Explizite Option
#
# Sendet eine Nachricht an die gesamte Gruppe.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ruft GameActions.SayParty(text, 0) auf. Null serial bedeutet Gruppennachricht; Zusammensetzung
    # Gruppen und Zustellung werden vom Server bestimmt.

    # Ruft GameActions.SayParty(text, 0) auf. Null serial bedeutet Gruppennachricht; Gruppenzusammensetzung und Zustellung werden vom Server bestimmt.
    Dim message = "Ready"
    If UO.IsOnline() Then
        UO.PartySay(message)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ruft GameActions.SayParty(text, 0) auf. Null serial bedeutet Gruppennachricht; Gruppenzusammensetzung und Zustellung werden vom Server bestimmt.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Sendet eine Nachricht an die gesamte Gruppe.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Integriertes Warten
    # keine Bestätigung.

    # Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.
    SendText("Ready")
End Sub

Sub SendText(message)
    # Das Beispiel überspringt hier die Leerzeile, nicht API
    If Len(message) > 0 Then
        UO.PartySay(message)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

---

[ru](API-UO-PartySay) · [en](API-UO-PartySay-en) · [uk](API-UO-PartySay-uk) · [de](API-UO-PartySay-de) · [fr](API-UO-PartySay-fr) · [it](API-UO-PartySay-it) · [es](API-UO-PartySay-es) · [zh-tw](API-UO-PartySay-zh-tw) · [ja](API-UO-PartySay-ja) · [ko](API-UO-PartySay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
