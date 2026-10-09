# UO.RequestStats

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert das Zeichen status von serial an.

## Genaue Syntax

```text
UO.RequestStats(ObjID:Any) -> Unit
```

## Parameter

- `id` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `ObjID` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `serialOrName` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- RequestStats ruft RequestMobileStatus(_world, serial, true) auf. Der Aufruf gibt kein Array von Merkmalen zurück und wartet nicht auf eine Antwort; GetHP/GetStr danach wird das lokale Modell gelesen.
- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Fordert das Zeichen status von serial an.

RequestStats ruft RequestMobileStatus(_world, serial, true) auf. Der Aufruf gibt kein Array von Merkmalen zurück und wartet nicht auf eine Antwort; GetHP/GetStr danach wird das lokale Modell gelesen.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. RequestStats

RequestStats ruft RequestMobileStatus(_world, serial, true) auf. Der Aufruf gibt kein Array von Merkmalen zurück und wartet nicht auf eine Antwort; GetHP/GetStr danach wird das lokale Modell gelesen.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `RequestStats`.

Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert das Zeichen status von serial an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fordert das Zeichen status von serial an.

    # Fordert das Zeichen status von serial an.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RequestStats(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert das Zeichen status von serial an.

### Explizite Option

```vb
# Explizite Option
#
# Fordert das Zeichen status von serial an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # RequestStats ruft RequestMobileStatus(_world, serial, true) auf. Der Aufruf gibt kein Array zurück
    # Eigenschaften und erwartet keine Antwort; GetHP/GetStr danach wird das lokale Modell gelesen.

    # RequestStats ruft RequestMobileStatus(_world, serial, true) auf. Der Aufruf gibt kein Array von Merkmalen zurück und wartet nicht auf eine Antwort; GetHP/GetStr danach wird das lokale Modell gelesen.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RequestStats(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- RequestStats ruft RequestMobileStatus(_world, serial, true) auf. Der Aufruf gibt kein Array von Merkmalen zurück und wartet nicht auf eine Antwort; GetHP/GetStr danach wird das lokale Modell gelesen.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert das Zeichen status von serial an.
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
        UO.RequestStats(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

---

[ru](API-UO-RequestStats) · [en](API-UO-RequestStats-en) · [uk](API-UO-RequestStats-uk) · [de](API-UO-RequestStats-de) · [fr](API-UO-RequestStats-fr) · [it](API-UO-RequestStats-it) · [es](API-UO-RequestStats-es) · [zh-tw](API-UO-RequestStats-zh-tw) · [ja](API-UO-RequestStats-ja) · [ko](API-UO-RequestStats-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
