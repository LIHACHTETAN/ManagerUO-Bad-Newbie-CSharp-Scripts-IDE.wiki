# UO.RequestContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert das Kontextmenü des Objekts an.

## Genaue Syntax

```text
UO.RequestContextMenu(ObjID:Any) -> Unit
```

## Parameter

- `id` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `ObjID` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `serialOrName` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge ruft GameActions.OpenPopupMenu auf. Die Antwort wird separat gespeichert und lautet GetContextMenu; Der Befehl wählt die Menüleiste nicht aus.
- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Fordert das Kontextmenü des Objekts an.

Bridge ruft GameActions.OpenPopupMenu auf. Die Antwort wird separat gespeichert und lautet GetContextMenu; Der Befehl wählt die Menüleiste nicht aus.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. RequestContextMenu

Bridge ruft GameActions.OpenPopupMenu auf. Die Antwort wird separat gespeichert und lautet GetContextMenu; Der Befehl wählt die Menüleiste nicht aus.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `RequestContextMenu`.

Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert das Kontextmenü des Objekts an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fordert das Kontextmenü des Objekts an.

    # Fordert das Kontextmenü des Objekts an.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RequestContextMenu(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert das Kontextmenü des Objekts an.

### Explizite Option

```vb
# Explizite Option
#
# Fordert das Kontextmenü des Objekts an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge ruft GameActions.OpenPopupMenu auf. Die Antwort wird separat gespeichert und gelesen
    # GetContextMenu; Der Befehl wählt die Menüleiste nicht aus.

    # Bridge ruft GameActions.OpenPopupMenu auf. Die Antwort wird separat gespeichert und lautet GetContextMenu; Der Befehl wählt die Menüleiste nicht aus.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RequestContextMenu(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge ruft GameActions.OpenPopupMenu auf. Die Antwort wird separat gespeichert und lautet GetContextMenu; Der Befehl wählt die Menüleiste nicht aus.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert das Kontextmenü des Objekts an.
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
        UO.RequestContextMenu(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

---

[ru](API-UO-RequestContextMenu) · [en](API-UO-RequestContextMenu-en) · [uk](API-UO-RequestContextMenu-uk) · [de](API-UO-RequestContextMenu-de) · [fr](API-UO-RequestContextMenu-fr) · [it](API-UO-RequestContextMenu-it) · [es](API-UO-RequestContextMenu-es) · [zh-tw](API-UO-RequestContextMenu-zh-tw) · [ja](API-UO-RequestContextMenu-ja) · [ko](API-UO-RequestContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
