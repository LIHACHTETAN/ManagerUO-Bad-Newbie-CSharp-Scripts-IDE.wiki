# UO.IgnoreReset

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löscht die normale Liste der ignorierten serial.

## Genaue Syntax

```text
UO.IgnoreReset() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge.IgnoreReset ruft State.IgnoredSerials.Clear auf. Entfernt alle serial aus diesem Filter, einschließlich derjenigen, die durch eine andere Suche in der allgemeinen bridge-Sitzung hinzugefügt wurden.
- Löscht keine benannten AddIgnoreLists, löscht keine Objekte und setzt die FindType-Ergebnisse nicht zurück.
- Im normalen Clienthost kommen diese Zustandsdaten aus GetPersistentState des Managers und sind für Skripte/Chat/Makros derselben Welt/desselben Profils gemeinsam, nicht privat für ein Skript. Ein anderer Prozess oder ausdrücklich unabhängiger InjectionRuntimeState hat einen anderen Zustand. Profil-Laden/-Bereinigen kann ihn ersetzen; gespeicherte serials müssen im geladenen Weltzustand geprüft werden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. IgnoreReset

Löscht die normale Liste der ignorierten serial.

Bridge.IgnoreReset ruft State.IgnoredSerials.Clear auf. Entfernt alle serial aus diesem Filter, einschließlich derjenigen, die durch eine andere Suche in der allgemeinen bridge-Sitzung hinzugefügt wurden.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `IgnoreReset`.

#### 2. IgnoreReset

Bridge.IgnoreReset ruft State.IgnoredSerials.Clear auf. Entfernt alle serial aus diesem Filter, einschließlich derjenigen, die durch eine andere Suche in der allgemeinen bridge-Sitzung hinzugefügt wurden.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IgnoreReset`.

Löscht keine benannten AddIgnoreLists, löscht keine Objekte und setzt die FindType-Ergebnisse nicht zurück.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Löscht die normale Liste der ignorierten serial.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Löscht die normale Liste der ignorierten serial.

    # Löscht die normale Liste der ignorierten serial.
    UO.IgnoreReset()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Löscht die normale Liste der ignorierten serial.

### Explizite Option

```vb
# Explizite Option
#
# Löscht die normale Liste der ignorierten serial.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge.IgnoreReset ruft State.IgnoredSerials.Clear auf. Entfernt alle serial aus diesem Filter,
    # einschließlich derjenigen, die durch eine andere Suche in der allgemeinen bridge-Sitzung hinzugefügt wurden.

    # Bridge.IgnoreReset ruft State.IgnoredSerials.Clear auf. Entfernt alle serial aus diesem Filter, einschließlich derjenigen, die durch eine andere Suche in der allgemeinen bridge-Sitzung hinzugefügt wurden.
    UO.Print(UO.GetIgnoreList())
    UO.IgnoreReset()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge.IgnoreReset ruft State.IgnoredSerials.Clear auf. Entfernt alle serial aus diesem Filter, einschließlich derjenigen, die durch eine andere Suche in der allgemeinen bridge-Sitzung hinzugefügt wurden.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Löscht die normale Liste der ignorierten serial.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Löscht keine benannten AddIgnoreLists, löscht keine Objekte und setzt die FindType-Ergebnisse nicht zurück.

    # Löscht keine benannten AddIgnoreLists, löscht keine Objekte und setzt die FindType-Ergebnisse nicht zurück.
    UO.Ignore("lasttarget")
    UO.IgnoreReset()
    UO.Print(UO.GetIgnoreList())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Löscht keine benannten AddIgnoreLists, löscht keine Objekte und setzt die FindType-Ergebnisse nicht zurück.

---

[ru](API-UO-IgnoreReset) · [en](API-UO-IgnoreReset-en) · [uk](API-UO-IgnoreReset-uk) · [de](API-UO-IgnoreReset-de) · [fr](API-UO-IgnoreReset-fr) · [it](API-UO-IgnoreReset-it) · [es](API-UO-IgnoreReset-es) · [zh-tw](API-UO-IgnoreReset-zh-tw) · [ja](API-UO-IgnoreReset-ja) · [ko](API-UO-IgnoreReset-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
