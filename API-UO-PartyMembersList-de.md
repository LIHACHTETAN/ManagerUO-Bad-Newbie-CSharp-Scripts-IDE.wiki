# UO.PartyMembersList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Bridge filtert die nicht leeren Einträge von Party.Members und speichert sie serial in Listenreihenfolge.

## Genaue Syntax

```text
UO.PartyMembersList() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Array Integer serial Mitglieder aus lokalem Party.Members. Leere Einträge/Serial=0 sind ausgeschlossen. Das Array ist möglicherweise leer.

## Verhalten

- Bridge filtert die nicht leeren Einträge von Party.Members und speichert sie serial in Listenreihenfolge. Der Anruf aktualisiert die Gruppe nicht vom Server und lädt keine Mitglieder ein.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Bridge filtert die nicht leeren Einträge von Party.Members und speichert sie serial in Listenreihenfolge.

Bridge filtert die nicht leeren Einträge von Party.Members und speichert sie serial in Listenreihenfolge. Der Anruf aktualisiert die Gruppe nicht vom Server und lädt keine Mitglieder ein.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. PartyMembersList

Bridge filtert die nicht leeren Einträge von Party.Members und speichert sie serial in Listenreihenfolge. Der Anruf aktualisiert die Gruppe nicht vom Server und lädt keine Mitglieder ein.

Array Integer serial Mitglieder aus lokalem Party.Members. Leere Einträge/Serial=0 sind ausgeschlossen. Das Array ist möglicherweise leer.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `PartyMembersList`.

Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Bridge filtert die nicht leeren Einträge von Party.Members und speichert sie serial in Listenreihenfolge.
#
# Array Integer serial Mitglieder aus lokalem Party.Members. Leere Einträge/Serial=0
# sind ausgeschlossen. Das Array ist möglicherweise leer.

Sub Main()
    # Bridge filtert die nicht leeren Einträge von Party.Members und speichert sie serial in Listenreihenfolge.

    # Bridge filtert die nicht leeren Einträge von Party.Members und speichert sie serial in Listenreihenfolge.
    Dim members = UO.PartyMembersList()
    UO.Print(UO.GetArrayLength(members))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge filtert die nicht leeren Einträge von Party.Members und speichert sie serial in Listenreihenfolge.

### Explizite Option

```vb
# Explizite Option
#
# Bridge filtert die nicht leeren Einträge von Party.Members und speichert sie serial in Listenreihenfolge.
#
# Array Integer serial Mitglieder aus lokalem Party.Members. Leere Einträge/Serial=0
# sind ausgeschlossen. Das Array ist möglicherweise leer.

Sub Main()
    # Bridge filtert die nicht leeren Einträge von Party.Members und speichert sie serial in Listenreihenfolge. Herausforderung
    # aktualisiert die Gruppe nicht vom Server und lädt keine Teilnehmer ein.

    # Bridge filtert die nicht leeren Einträge von Party.Members und speichert sie serial in Listenreihenfolge. Der Anruf aktualisiert die Gruppe nicht vom Server und lädt keine Mitglieder ein.
    Dim members = UO.PartyMembersList()
    If UO.GetArrayLength(members) > 0 Then
        UO.Print(Hex(members[0]))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge filtert die nicht leeren Einträge von Party.Members und speichert sie serial in Listenreihenfolge. Der Anruf aktualisiert die Gruppe nicht vom Server und lädt keine Mitglieder ein.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Bridge filtert die nicht leeren Einträge von Party.Members und speichert sie serial in Listenreihenfolge.
#
# Array Integer serial Mitglieder aus lokalem Party.Members. Leere Einträge/Serial=0
# sind ausgeschlossen. Das Array ist möglicherweise leer.

Sub Main()
    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; getrennt
    # Die Messwerte können verschiedene Zustände anzeigen.

    # Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
    Dim before = UO.PartyMembersList()
    UO.Wait(500)
    Dim after = UO.PartyMembersList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, target und automatisches Update; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

---

[ru](API-UO-PartyMembersList) · [en](API-UO-PartyMembersList-en) · [uk](API-UO-PartyMembersList-uk) · [de](API-UO-PartyMembersList-de) · [fr](API-UO-PartyMembersList-fr) · [it](API-UO-PartyMembersList-it) · [es](API-UO-PartyMembersList-es) · [zh-tw](API-UO-PartyMembersList-zh-tw) · [ja](API-UO-PartyMembersList-ja) · [ko](API-UO-PartyMembersList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
