# UO.Ignore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fügt serial zur normalen Such-Ignorierliste hinzu oder entfernt sie.

## Genaue Syntax

```text
UO.Ignore(ObjID:Any) -> Unit
UO.Ignore(id:Any, stateValue:Any) -> Unit
UO.Ignore(id:Integer) -> Unit
UO.Ignore(id:String) -> Unit
```

## Parameter

- `id` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `ObjID` — Serial/ID-Objekt: Integer, numerische/hex-Zeichenfolge oder etablierter Alias, zum Beispiel "lasttarget". Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `stateValue` — Optionaler Modus. Die Zahl 0 schaltet aus, eine Zahl ungleich Null schaltet ein. Die Zeilen "off", "false" (ohne Berücksichtigung der Groß-/Kleinschreibung) und genau "0" sind ausgeschaltet; Jede andere Zeile enthält. Ohne Modusargument - hinzufügen.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Ignore(id) ruft bridge.Ignore(serial) auf, wodurch serial zu State.IgnoredSerials hinzugefügt wird. Ignore(id,stateValue) wählt Ignore oder Unignore aus. Jede nicht leere Zeichenfolge kann nicht als wahr betrachtet werden: Die aufgelisteten Escape-Wörter werden separat verarbeitet.
- Dies ist ein Suchfilter, der kein Objekt ausblendet oder löscht. Benannte Filter vom Typ AddIgnoreList werden separat gespeichert.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. Ignore

Fügt serial zur normalen Such-Ignorierliste hinzu oder entfernt sie.

Ignore(id) ruft bridge.Ignore(serial) auf, wodurch serial zu State.IgnoredSerials hinzugefügt wird. Ignore(id,stateValue) wählt Ignore oder Unignore aus. Jede nicht leere Zeichenfolge kann nicht als wahr betrachtet werden: Die aufgelisteten Escape-Wörter werden separat verarbeitet.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Ignore`.

#### 2. Ignore

Ignore(id) ruft bridge.Ignore(serial) auf, wodurch serial zu State.IgnoredSerials hinzugefügt wird. Ignore(id,stateValue) wählt Ignore oder Unignore aus. Jede nicht leere Zeichenfolge kann nicht als wahr betrachtet werden: Die aufgelisteten Escape-Wörter werden separat verarbeitet.

Dies ist ein Suchfilter, der kein Objekt ausblendet oder löscht. Benannte Filter vom Typ AddIgnoreList werden separat gespeichert.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Ignore`.

#### 3. Unignore

Dies ist ein Suchfilter, der kein Objekt ausblendet oder löscht. Benannte Filter vom Typ AddIgnoreList werden separat gespeichert.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Unignore`.

Dies ist ein Suchfilter, der kein Objekt ausblendet oder löscht. Benannte Filter vom Typ AddIgnoreList werden separat gespeichert.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Fügt serial zur normalen Such-Ignorierliste hinzu oder entfernt sie.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Fügt serial zur normalen Such-Ignorierliste hinzu oder entfernt sie.

    # Fügt serial zur normalen Such-Ignorierliste hinzu oder entfernt sie.
    UO.Ignore("lasttarget")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Fügt serial zur normalen Such-Ignorierliste hinzu oder entfernt sie.

### Explizite Option

```vb
# Explizite Option
#
# Fügt serial zur normalen Such-Ignorierliste hinzu oder entfernt sie.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ignore(id) ruft bridge.Ignore(serial) auf, wodurch serial zu State.IgnoredSerials hinzugefügt wird.
    # Ignore(id,stateValue) wählt Ignore oder Unignore aus. Es können keine nicht leeren Zeichenfolgen gezählt werden
    # true: Die aufgelisteten Schaltwörter werden separat verarbeitet.

    # Ignore(id) ruft bridge.Ignore(serial) auf, wodurch serial zu State.IgnoredSerials hinzugefügt wird. Ignore(id,stateValue) wählt Ignore oder Unignore aus. Jede nicht leere Zeichenfolge kann nicht als wahr betrachtet werden: Die aufgelisteten Escape-Wörter werden separat verarbeitet.
    UO.Ignore("lasttarget", "off")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ignore(id) ruft bridge.Ignore(serial) auf, wodurch serial zu State.IgnoredSerials hinzugefügt wird. Ignore(id,stateValue) wählt Ignore oder Unignore aus. Jede nicht leere Zeichenfolge kann nicht als wahr betrachtet werden: Die aufgelisteten Escape-Wörter werden separat verarbeitet.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Fügt serial zur normalen Such-Ignorierliste hinzu oder entfernt sie.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Dies ist ein Suchfilter, der kein Objekt ausblendet oder löscht. Benannte Filter der Typen AddIgnoreList
    # werden separat gespeichert.

    # Dies ist ein Suchfilter, der kein Objekt ausblendet oder löscht. Benannte Filter vom Typ AddIgnoreList werden separat gespeichert.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Ignore(id, 1)
        UO.Print(UO.GetIgnoreList())
        UO.Ignore(id, 0)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Dies ist ein Suchfilter, der kein Objekt ausblendet oder löscht. Benannte Filter vom Typ AddIgnoreList werden separat gespeichert.

---

[ru](API-UO-Ignore) · [en](API-UO-Ignore-en) · [uk](API-UO-Ignore-uk) · [de](API-UO-Ignore-de) · [fr](API-UO-Ignore-fr) · [it](API-UO-Ignore-it) · [es](API-UO-Ignore-es) · [zh-tw](API-UO-Ignore-zh-tw) · [ja](API-UO-Ignore-ja) · [ko](API-UO-Ignore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
