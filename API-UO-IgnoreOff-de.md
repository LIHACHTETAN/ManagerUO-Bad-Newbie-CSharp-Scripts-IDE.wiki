# UO.IgnoreOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Entfernt einen serial aus der normalen Ignorierliste.

## Genaue Syntax

```text
UO.IgnoreOff(ObjID:Any) -> Unit
```

## Parameter

- `id` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `ObjID` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `serialOrName` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge.Unignore entfernt ID aus State.IgnoredSerials. Andere serial- und benannte AddIgnoreList-Filter werden nicht gelöscht; Gegenstände werden nicht aus der Welt entfernt.
- Lokale Änderung des Suchfilters; Pakete werden nicht gesendet.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Entfernt einen serial aus der normalen Ignorierliste.

Bridge.Unignore entfernt ID aus State.IgnoredSerials. Andere serial- und benannte AddIgnoreList-Filter werden nicht gelöscht; Gegenstände werden nicht aus der Welt entfernt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. Unignore

Bridge.Unignore entfernt ID aus State.IgnoredSerials. Andere serial- und benannte AddIgnoreList-Filter werden nicht gelöscht; Gegenstände werden nicht aus der Welt entfernt.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Unignore`.

Lokale Änderung des Suchfilters; Pakete werden nicht gesendet.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Entfernt einen serial aus der normalen Ignorierliste.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Entfernt einen serial aus der normalen Ignorierliste.

    # Entfernt einen serial aus der normalen Ignorierliste.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Entfernt einen serial aus der normalen Ignorierliste.

### Explizite Option

```vb
# Explizite Option
#
# Entfernt einen serial aus der normalen Ignorierliste.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge.Unignore entfernt ID aus State.IgnoredSerials. Andere serial und benannte Filter
    # AddIgnoreList werden nicht gelöscht; Gegenstände werden nicht aus der Welt entfernt.

    # Bridge.Unignore entfernt ID aus State.IgnoredSerials. Andere serial- und benannte AddIgnoreList-Filter werden nicht gelöscht; Gegenstände werden nicht aus der Welt entfernt.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge.Unignore entfernt ID aus State.IgnoredSerials. Andere serial- und benannte AddIgnoreList-Filter werden nicht gelöscht; Gegenstände werden nicht aus der Welt entfernt.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Entfernt einen serial aus der normalen Ignorierliste.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Lokale Änderung des Suchfilters; Pakete werden nicht gesendet.

    # Lokale Änderung des Suchfilters; Pakete werden nicht gesendet.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists prüft nur, ob lokale Objekte geladen werden
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Lokale Änderung des Suchfilters; Pakete werden nicht gesendet.

---

[ru](API-UO-IgnoreOff) · [en](API-UO-IgnoreOff-en) · [uk](API-UO-IgnoreOff-uk) · [de](API-UO-IgnoreOff-de) · [fr](API-UO-IgnoreOff-fr) · [it](API-UO-IgnoreOff-it) · [es](API-UO-IgnoreOff-es) · [zh-tw](API-UO-IgnoreOff-zh-tw) · [ja](API-UO-IgnoreOff-ja) · [ko](API-UO-IgnoreOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
