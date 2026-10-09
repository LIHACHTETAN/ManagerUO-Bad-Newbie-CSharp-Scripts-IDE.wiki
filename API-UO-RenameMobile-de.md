# UO.RenameMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert eine Änderung des Charakter-/Haustiernamens an.

## Genaue Syntax

```text
UO.RenameMobile(MobID:Any, NewName:Any) -> Unit
```

## Parameter

- `mobile` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `MobID` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `newName` — Text über ToString; als übermittelt gespeichert.
- `NewName` — Text über ToString; als übermittelt gespeichert.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Die Reihenfolge lautet serial, dann der neue Name. Bridge.RenameMobile ruft GameActions.Rename(serial, name) auf. API überprüft CanChangeName nicht und ändert den lokalen Name selbst nicht.
- Der Server prüft die Berechtigung zum Umbenennen. Überprüfen Sie bei Haustieren zuerst MobileCanBeRenamed. Die Anfrage stellt keine Garantie für die Annahme des Namens dar.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Fordert eine Änderung des Charakter-/Haustiernamens an.

Die Reihenfolge lautet serial, dann der neue Name. Bridge.RenameMobile ruft GameActions.Rename(serial, name) auf. API überprüft CanChangeName nicht und ändert den lokalen Name selbst nicht.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. RenameMobile

Die Reihenfolge lautet serial, dann der neue Name. Bridge.RenameMobile ruft GameActions.Rename(serial, name) auf. API überprüft CanChangeName nicht und ändert den lokalen Name selbst nicht.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `RenameMobile`.

Der Server prüft die Berechtigung zum Umbenennen. Überprüfen Sie bei Haustieren zuerst MobileCanBeRenamed. Die Anfrage stellt keine Garantie für die Annahme des Namens dar.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fordert eine Änderung des Charakter-/Haustiernamens an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fordert eine Änderung des Charakter-/Haustiernamens an.

    # Fordert eine Änderung des Charakter-/Haustiernamens an.
    Dim id = UO.GetSerial("lasttarget")
    If UO.MobileCanBeRenamed(id) Then
        UO.RenameMobile(id, "Companion")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fordert eine Änderung des Charakter-/Haustiernamens an.

### Explizite Option

```vb
# Explizite Option
#
# Fordert eine Änderung des Charakter-/Haustiernamens an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Die Reihenfolge lautet serial, dann der neue Name. Bridge.RenameMobile ruft GameActions.Rename(serial,
    # name). API überprüft CanChangeName nicht und ändert das lokale Name selbst nicht.

    # Die Reihenfolge lautet serial, dann der neue Name. Bridge.RenameMobile ruft GameActions.Rename(serial, name) auf. API überprüft CanChangeName nicht und ändert den lokalen Name selbst nicht.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) And UO.MobileCanBeRenamed(id) Then
        UO.RenameMobile(id, "Guardian")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Die Reihenfolge lautet serial, dann der neue Name. Bridge.RenameMobile ruft GameActions.Rename(serial, name) auf. API überprüft CanChangeName nicht und ändert den lokalen Name selbst nicht.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fordert eine Änderung des Charakter-/Haustiernamens an.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Der Server prüft die Berechtigung zum Umbenennen. Überprüfen Sie bei Haustieren zuerst MobileCanBeRenamed.
    # Die Anfrage stellt keine Garantie für die Annahme des Namens dar.

    # Der Server prüft die Berechtigung zum Umbenennen. Überprüfen Sie bei Haustieren zuerst MobileCanBeRenamed. Die Anfrage stellt keine Garantie für die Annahme des Namens dar.
    RenamePet(UO.GetSerial("lasttarget"), "Companion")
End Sub

Sub RenamePet(id, name)
    # Die lokale Attributprüfung ermöglicht das Senden einer Anfrage
    If UO.MobileCanBeRenamed(id) And Len(name) > 0 Then
        UO.RenameMobile(id, name)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Der Server prüft die Berechtigung zum Umbenennen. Überprüfen Sie bei Haustieren zuerst MobileCanBeRenamed. Die Anfrage stellt keine Garantie für die Annahme des Namens dar.

---

[ru](API-UO-RenameMobile) · [en](API-UO-RenameMobile-en) · [uk](API-UO-RenameMobile-uk) · [de](API-UO-RenameMobile-de) · [fr](API-UO-RenameMobile-fr) · [it](API-UO-RenameMobile-it) · [es](API-UO-RenameMobile-es) · [zh-tw](API-UO-RenameMobile-zh-tw) · [ja](API-UO-RenameMobile-ja) · [ko](API-UO-RenameMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
