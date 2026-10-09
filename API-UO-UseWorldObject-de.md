# UO.UseWorldObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löst serialOrName bis GetObject auf und ruft UseObject auf. Der Zeichenfolgenname ist ein Objektalias, nicht der Name graphic/type.

## Genaue Syntax

```text
UO.UseWorldObject(serialOrName:Any) -> Unit
```

## Parameter

- `id` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `ObjID` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `serialOrName` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- In metadata direkt auf UserObject registriert. Dies ist eine normale Verwendung von serial und nicht das Durchsuchen der gesamten Serverwelt.
- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. UserObject

Löst serialOrName bis GetObject auf und ruft UseObject auf. Der Zeichenfolgenname ist ein Objektalias, nicht der Name graphic/type.

In metadata direkt auf UserObject registriert. Dies ist eine normale Verwendung von serial und nicht das Durchsuchen der gesamten Serverwelt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `UserObject`.

#### 2. UseObject

In metadata direkt auf UserObject registriert. Dies ist eine normale Verwendung von serial und nicht das Durchsuchen der gesamten Serverwelt.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UseObject`.

Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Löst serialOrName bis GetObject auf und ruft UseObject auf. Der Stringname ist kein Objektalias
# Namen graphic/type.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Löst serialOrName bis GetObject auf und ruft UseObject auf. Der Stringname ist kein Objektalias
    # Namen graphic/type.

    # Löst serialOrName bis GetObject auf und ruft UseObject auf. Der Zeichenfolgenname ist ein Objektalias, nicht der Name graphic/type.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseWorldObject(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Löst serialOrName bis GetObject auf und ruft UseObject auf. Der Zeichenfolgenname ist ein Objektalias, nicht der Name graphic/type.

### Explizite Option

```vb
# Explizite Option
#
# Löst serialOrName bis GetObject auf und ruft UseObject auf. Der Stringname ist kein Objektalias
# Namen graphic/type.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # In metadata direkt auf UserObject registriert. Dies ist eine normale Verwendung von serial, keine Suche
    # in der gesamten Serverwelt.

    # In metadata direkt auf UserObject registriert. Dies ist eine normale Verwendung von serial und nicht das Durchsuchen der gesamten Serverwelt.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseWorldObject(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- In metadata direkt auf UserObject registriert. Dies ist eine normale Verwendung von serial und nicht das Durchsuchen der gesamten Serverwelt.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Löst serialOrName bis GetObject auf und ruft UseObject auf. Der Stringname ist kein Objektalias
# Namen graphic/type.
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
        UO.UseWorldObject(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

---

[ru](API-UO-UseWorldObject) · [en](API-UO-UseWorldObject-en) · [uk](API-UO-UseWorldObject-uk) · [de](API-UO-UseWorldObject-de) · [fr](API-UO-UseWorldObject-fr) · [it](API-UO-UseWorldObject-it) · [es](API-UO-UseWorldObject-es) · [zh-tw](API-UO-UseWorldObject-zh-tw) · [ja](API-UO-UseWorldObject-ja) · [ko](API-UO-UseWorldObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
