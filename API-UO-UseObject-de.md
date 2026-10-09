# UO.UseObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert die Verwendung des Objekts durch serial an. Bridge ruft GameActions.DoubleClick auf; Der Artikel wird nicht nach type durchsucht.

## Genaue Syntax

```text
UO.UseObject(ObjID:Any) -> Unit
UO.UseObject(id:Integer) -> Unit
UO.UseObject(id:String) -> Unit
```

## Parameter

- `id` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `ObjID` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `serialOrName` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- GetObject löst Alias auf; unbekannter Name ergibt -1. Nach dem Aufruf von runtime wird TicksUse mit dem Wert von UO.Timer aktualisiert. Dies ist der Zeitpunkt der Anfrage, nicht die Bestätigung des Servers.
- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. UseObject

Fordert die Verwendung des Objekts durch serial an. Bridge ruft GameActions.DoubleClick auf; Der Artikel wird nicht nach type durchsucht.

GetObject löst Alias auf; unbekannter Name ergibt -1. Nach dem Aufruf von runtime wird TicksUse mit dem Wert von UO.Timer aktualisiert. Dies ist der Zeitpunkt der Anfrage, nicht die Bestätigung des Servers.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `UseObject`.

#### 2. UseObject

GetObject löst Alias auf; unbekannter Name ergibt -1. Nach dem Aufruf von runtime wird TicksUse mit dem Wert von UO.Timer aktualisiert. Dies ist der Zeitpunkt der Anfrage, nicht die Bestätigung des Servers.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UseObject`.

Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert die Verwendung des Objekts durch serial an. Bridge ruft GameActions.DoubleClick auf; Thema
# nicht nach type gesucht.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fordert die Verwendung des Objekts durch serial an. Bridge ruft GameActions.DoubleClick auf; Thema
    # nicht nach type gesucht.

    # Fordert die Verwendung des Objekts durch serial an. Bridge ruft GameActions.DoubleClick auf; Der Artikel wird nicht nach type durchsucht.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert die Verwendung des Objekts durch serial an. Bridge ruft GameActions.DoubleClick auf; Der Artikel wird nicht nach type durchsucht.

### Explizite Option

```vb
# Explizite Option
#
# Fordert die Verwendung des Objekts durch serial an. Bridge ruft GameActions.DoubleClick auf; Thema
# nicht nach type gesucht.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # GetObject löst Alias auf; unbekannter Name ergibt -1. Nach dem Aufruf von runtime wird TicksUse aktualisiert
    # Wert UO.Timer; Dies ist der Zeitpunkt der Anfrage, nicht die Bestätigung des Servers.

    # GetObject löst Alias auf; unbekannter Name ergibt -1. Nach dem Aufruf von runtime wird TicksUse mit dem Wert von UO.Timer aktualisiert. Dies ist der Zeitpunkt der Anfrage, nicht die Bestätigung des Servers.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- GetObject löst Alias auf; unbekannter Name ergibt -1. Nach dem Aufruf von runtime wird TicksUse mit dem Wert von UO.Timer aktualisiert. Dies ist der Zeitpunkt der Anfrage, nicht die Bestätigung des Servers.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert die Verwendung des Objekts durch serial an. Bridge ruft GameActions.DoubleClick auf; Thema
# nicht nach type gesucht.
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
        UO.UseObject(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

---

[ru](API-UO-UseObject) · [en](API-UO-UseObject-en) · [uk](API-UO-UseObject-uk) · [de](API-UO-UseObject-de) · [fr](API-UO-UseObject-fr) · [it](API-UO-UseObject-it) · [es](API-UO-UseObject-es) · [zh-tw](API-UO-UseObject-zh-tw) · [ja](API-UO-UseObject-ja) · [ko](API-UO-UseObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
