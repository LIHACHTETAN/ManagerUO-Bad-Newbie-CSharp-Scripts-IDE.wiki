# UO.SetScriptName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ändert den Anzeigenamen eines aktiven Laufs zur Unterscheidung in der Liste und über GetScriptName.

## Genaue Syntax

```text
UO.SetScriptName(ScriptIndex:Any, Value:Any) -> Unit
```

## Parameter

- `ScriptIndex` — ScriptIndex ist erforderlich: aktueller Index aus GetScriptsList, beginnend mit 0, 1, 2… Keine Seriennummer, kein Pfad und kein StartScript-Ergebnis. Negative oder nicht vorhandene Indizes ändern nichts.
- `Value` — Value ist erforderlich und wird in String umgewandelt. Leerzeichen und leere Namen sind erlaubt. Es ist eine Laufbezeichnung, keine Umbenennung der Datei oder Quellprozedur.

## Rückgabewert

Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1 läuft, 2 pausiert.

## Verhalten

- Betrifft nur diese Sitzung. Ein Editor-Tab ohne Ausführung ist kein aktiver Lauf. Stoppen löscht keine Datei und trennt keine Serververbindung.
- Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.
- Nur der aktuelle Lauf wird umbenannt. Ein neuer Lauf erhält wieder den Prozedurnamen. Datei, Sub-Quelltext, Pfad und Schlüssel bleiben gleich. Leere oder gleiche Namen sind erlaubt; zur Unterscheidung den Pfad prüfen. paused im Namen setzt keine Pause.

### Interne Funktionen: vom Aufruf zum Ergebnis

Dies sind echte C#-Methoden. FindNamedRun/FindFileRun sind normale Basic-Hilfsfunktionen und in den Beispielen vollständig definiert.

#### 1. ExecuteClientApiCompatibility

Der Dispatcher wandelt den Index in Integer und den Namen in String um, ruft die Brücke auf und liefert Unit.

Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1 läuft, 2 pausiert.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. SetScriptName

Die Brücke leitet die Aktion an die Ausführungsverwaltung dieser Sitzung weiter.

Betrifft nur diese Sitzung. Ein Editor-Tab ohne Ausführung ist kein aktiver Lauf. Stoppen löscht keine Datei und trennt keine Serververbindung.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetScriptName`.

#### 3. SetScriptName

Nur der aktuelle Lauf wird umbenannt. Ein neuer Lauf erhält wieder den Prozedurnamen. Datei, Sub-Quelltext, Pfad und Schlüssel bleiben gleich. Leere oder gleiche Namen sind erlaubt; zur Unterscheidung den Pfad prüfen. paused im Namen setzt keine Pause.

Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.

Projektquelle: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; Funktion `SetScriptName`.

#### 4. MarkRuntimeStateChanged

MarkRuntimeStateChanged erhöht nach einer Umbenennung die Revision, damit die Oberfläche den Namen aktualisieren kann.

Nur der aktuelle Lauf wird umbenannt. Ein neuer Lauf erhält wieder den Prozedurnamen. Datei, Sub-Quelltext, Pfad und Schlüssel bleiben gleich. Leere oder gleiche Namen sind erlaubt; zur Unterscheidung den Pfad prüfen. paused im Namen setzt keine Pause.

Projektquelle: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; Funktion `MarkRuntimeStateChanged`.

Betrifft nur diese Sitzung. Ein Editor-Tab ohne Ausführung ist kein aktiver Lauf. Stoppen löscht keine Datei und trennt keine Serververbindung.


## Beispiele

### Aufgabe benennen

```vb
# Aufgabe benennen
#
# Ändert den Anzeigenamen eines aktiven Laufs zur Unterscheidung in der Liste und über
# GetScriptName.
#
# Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1
# läuft, 2 pausiert.

SUB Main()
    # MineOre wird unter den aktiven Läufen gesucht; Mining ist der neue Name. Die beispielhaften
    # Namen in Anführungszeichen sind austauschbar.
    # Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die
    # Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu
    # suchen und keinen Index über Wait hinweg behalten.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.SetScriptName(index, "Mining")
    End If
END SUB

Function FindNamedRun(wanted) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If UO.GetScriptName(index) = wanted Then
            Return index
        End If
    Next
    Return -1
End Function
```

**Erläuterung der Parameter und Ausführung:**

- MineOre wird unter den aktiven Läufen gesucht; Mining ist der neue Name. Die beispielhaften Namen in Anführungszeichen sind austauschbar.
- Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.

### Nach Dateien unterscheiden

```vb
# Nach Dateien unterscheiden
#
# Ändert den Anzeigenamen eines aktiven Laufs zur Unterscheidung in der Liste und über
# GetScriptName.
#
# Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1
# läuft, 2 pausiert.

SUB Main()
    # wantedPath durch den eigenen Pfad ersetzen. Nur der erste Lauf wird umbenannt; die Datei
    # bleibt am bisherigen Ort.
    # Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die
    # Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu
    # suchen und keinen Index über Wait hinweg behalten.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.SetScriptName(index, "Worker A")
    End If
END SUB

Function FindFileRun(wantedPath) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If LCase(Replace(UO.GetScriptPath(index), Chr(92), "/")) = LCase(Replace(wantedPath, Chr(92), "/")) Then
            Return index
        End If
    Next
    Return -1
End Function
```

**Erläuterung der Parameter und Ausführung:**

- wantedPath durch den eigenen Pfad ersetzen. Nur der erste Lauf wird umbenannt; die Datei bleibt am bisherigen Ort.
- Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.

### Zustand in den Namen aufnehmen

```vb
# Zustand in den Namen aufnehmen
#
# Ändert den Anzeigenamen eines aktiven Laufs zur Unterscheidung in der Liste und über
# GetScriptName.
#
# Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1
# läuft, 2 pausiert.

SUB Main()
    # Zustand 2 ergänzt paused. Die einmalige Bezeichnung aktualisiert sich beim Fortsetzen nicht
    # und steuert die Pause nicht.
    # Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die
    # Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu
    # suchen und keinen Index über Wait hinweg behalten.

    Dim index = FindNamedRun("Mining")
    If index >= 0 Then
        Dim newName = "Mining"
        If UO.GetScriptState(index) = 2 Then
            newName = "Mining (paused)"
        End If
        UO.SetScriptName(index, newName)
    End If
END SUB

Function FindNamedRun(wanted) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If UO.GetScriptName(index) = wanted Then
            Return index
        End If
    Next
    Return -1
End Function
```

**Erläuterung der Parameter und Ausführung:**

- Zustand 2 ergänzt paused. Die einmalige Bezeichnung aktualisiert sich beim Fortsetzen nicht und steuert die Pause nicht.
- Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.

---

[ru](API-UO-SetScriptName) · [en](API-UO-SetScriptName-en) · [uk](API-UO-SetScriptName-uk) · [de](API-UO-SetScriptName-de) · [fr](API-UO-SetScriptName-fr) · [it](API-UO-SetScriptName-it) · [es](API-UO-SetScriptName-es) · [zh-tw](API-UO-SetScriptName-zh-tw) · [ja](API-UO-SetScriptName-ja) · [ko](API-UO-SetScriptName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
