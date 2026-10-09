# UO.RemoveFromParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert die Entfernung eines Gruppenmitglieds durch serial an.

## Genaue Syntax

```text
UO.RemoveFromParty(ObjID:Any) -> Unit
```

## Parameter

- `id` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `ObjID` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `serialOrName` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- PartyRemove ruft RequestPartyRemoveMember auf. Die Auflösung hängt von der Rolle des aktuellen Charakters und Servers ab; Die Teilnehmerliste wird durch diesen Befehl nicht synchron geändert.
- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Fordert die Entfernung eines Gruppenmitglieds durch serial an.

PartyRemove ruft RequestPartyRemoveMember auf. Die Auflösung hängt von der Rolle des aktuellen Charakters und Servers ab; Die Teilnehmerliste wird durch diesen Befehl nicht synchron geändert.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. PartyRemove

PartyRemove ruft RequestPartyRemoveMember auf. Die Auflösung hängt von der Rolle des aktuellen Charakters und Servers ab; Die Teilnehmerliste wird durch diesen Befehl nicht synchron geändert.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `PartyRemove`.

Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert die Entfernung eines Gruppenmitglieds durch serial an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fordert die Entfernung eines Gruppenmitglieds durch serial an.

    # Fordert die Entfernung eines Gruppenmitglieds durch serial an.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert die Entfernung eines Gruppenmitglieds durch serial an.

### Explizite Option

```vb
# Explizite Option
#
# Fordert die Entfernung eines Gruppenmitglieds durch serial an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # PartyRemove ruft RequestPartyRemoveMember auf. Die Auflösung hängt von der Rolle des aktuellen Charakters ab
    # Server; Die Teilnehmerliste wird durch diesen Befehl nicht synchron geändert.

    # PartyRemove ruft RequestPartyRemoveMember auf. Die Auflösung hängt von der Rolle des aktuellen Charakters und Servers ab; Die Teilnehmerliste wird durch diesen Befehl nicht synchron geändert.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- PartyRemove ruft RequestPartyRemoveMember auf. Die Auflösung hängt von der Rolle des aktuellen Charakters und Servers ab; Die Teilnehmerliste wird durch diesen Befehl nicht synchron geändert.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert die Entfernung eines Gruppenmitglieds durch serial an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Integriertes Warten
    # keine Bestätigung.

    # Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists prüft nur, ob lokale Objekte geladen werden
    If UO.Exists(id) Then
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

---

[ru](API-UO-RemoveFromParty) · [en](API-UO-RemoveFromParty-en) · [uk](API-UO-RemoveFromParty-uk) · [de](API-UO-RemoveFromParty-de) · [fr](API-UO-RemoveFromParty-fr) · [it](API-UO-RemoveFromParty-it) · [es](API-UO-RemoveFromParty-es) · [zh-tw](API-UO-RemoveFromParty-zh-tw) · [ja](API-UO-RemoveFromParty-ja) · [ko](API-UO-RemoveFromParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
