# UO.UseOtherPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Verwendet das angegebene serial bis bridge.UseObject und schaltet normalerweise ein paperdoll-Zeichen frei.

## Genaue Syntax

```text
UO.UseOtherPaperdollScroll(ObjID:Any) -> Unit
```

## Parameter

- `id` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `ObjID` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `serialOrName` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ObjID bezieht sich auf das Zeichen, nicht auf die Scroll-Taste ID. Der Aufruf liest die paperdoll-Struktur nicht und wartet nicht darauf, dass sie geöffnet wird.
- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Verwendet das angegebene serial bis bridge.UseObject und schaltet normalerweise ein paperdoll-Zeichen frei.

ObjID bezieht sich auf das Zeichen, nicht auf die Scroll-Taste ID. Der Aufruf liest die paperdoll-Struktur nicht und wartet nicht darauf, dass sie geöffnet wird.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. UseObject

ObjID bezieht sich auf das Zeichen, nicht auf die Scroll-Taste ID. Der Aufruf liest die paperdoll-Struktur nicht und wartet nicht darauf, dass sie geöffnet wird.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UseObject`.

Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Verwendet das angegebene serial bis bridge.UseObject und schaltet normalerweise ein paperdoll-Zeichen frei.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Verwendet das angegebene serial bis bridge.UseObject und schaltet normalerweise ein paperdoll-Zeichen frei.

    # Verwendet das angegebene serial bis bridge.UseObject und schaltet normalerweise ein paperdoll-Zeichen frei.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Verwendet das angegebene serial bis bridge.UseObject und schaltet normalerweise ein paperdoll-Zeichen frei.

### Explizite Option

```vb
# Explizite Option
#
# Verwendet das angegebene serial bis bridge.UseObject und schaltet normalerweise ein paperdoll-Zeichen frei.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ObjID bezieht sich auf das Zeichen, nicht auf die Scroll-Taste ID. Der Aufruf liest die Struktur paperdoll und nicht
    # wartet nicht darauf, dass es geöffnet wird.

    # ObjID bezieht sich auf das Zeichen, nicht auf die Scroll-Taste ID. Der Aufruf liest die paperdoll-Struktur nicht und wartet nicht darauf, dass sie geöffnet wird.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ObjID bezieht sich auf das Zeichen, nicht auf die Scroll-Taste ID. Der Aufruf liest die paperdoll-Struktur nicht und wartet nicht darauf, dass sie geöffnet wird.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Verwendet das angegebene serial bis bridge.UseObject und schaltet normalerweise ein paperdoll-Zeichen frei.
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
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge sendet eine Anfrage im Spielstream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

---

[ru](API-UO-UseOtherPaperdollScroll) · [en](API-UO-UseOtherPaperdollScroll-en) · [uk](API-UO-UseOtherPaperdollScroll-uk) · [de](API-UO-UseOtherPaperdollScroll-de) · [fr](API-UO-UseOtherPaperdollScroll-fr) · [it](API-UO-UseOtherPaperdollScroll-it) · [es](API-UO-UseOtherPaperdollScroll-es) · [zh-tw](API-UO-UseOtherPaperdollScroll-zh-tw) · [ja](API-UO-UseOtherPaperdollScroll-ja) · [ko](API-UO-UseOtherPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
