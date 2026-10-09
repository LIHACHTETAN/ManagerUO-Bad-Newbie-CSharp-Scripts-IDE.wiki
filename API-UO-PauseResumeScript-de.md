# UO.PauseResumeScript

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Schaltet die manuelle Pause eines aktiven Laufs um und behält dessen Ausführungszustand.

## Genaue Syntax

```text
UO.PauseResumeScript(ScriptIndex:Any) -> Unit
```

## Parameter

- `ScriptIndex` — ScriptIndex ist erforderlich: aktueller Index aus GetScriptsList, beginnend mit 0, 1, 2… Keine Seriennummer, kein Pfad und kein StartScript-Ergebnis. Negative oder nicht vorhandene Indizes ändern nichts.

## Rückgabewert

Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1 läuft, 2 pausiert.

## Verhalten

- Betrifft nur diese Sitzung. Ein Editor-Tab ohne Ausführung ist kein aktiver Lauf. Stoppen löscht keine Datei und trennt keine Serververbindung.
- Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.
- Schaltet das manuelle Flag um; bedeutet nicht immer Fortsetzen. Manuelle und Verbindungsverlustpause sind unabhängig. Die erste hebt die zweite nicht auf; Zustand 2 nennt die Ursache nicht. Ein selbst pausiertes Skript erreicht seinen Fortsetzen-Aufruf nicht mehr: IDE, Manager oder ein anderes Skript verwenden.

### Interne Funktionen: vom Aufruf zum Ergebnis

Dies sind echte C#-Methoden. FindNamedRun/FindFileRun sind normale Basic-Hilfsfunktionen und in den Beispielen vollständig definiert.

#### 1. ExecuteClientApiCompatibility

Der Dispatcher wandelt den Index in Integer und den Namen in String um, ruft die Brücke auf und liefert Unit.

Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1 läuft, 2 pausiert.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. PauseResumeScript

Die Brücke leitet die Aktion an die Ausführungsverwaltung dieser Sitzung weiter.

Betrifft nur diese Sitzung. Ein Editor-Tab ohne Ausführung ist kein aktiver Lauf. Stoppen löscht keine Datei und trennt keine Serververbindung.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `PauseResumeScript`.

#### 3. PauseResumeScript

Schaltet das manuelle Flag um; bedeutet nicht immer Fortsetzen. Manuelle und Verbindungsverlustpause sind unabhängig. Die erste hebt die zweite nicht auf; Zustand 2 nennt die Ursache nicht. Ein selbst pausiertes Skript erreicht seinen Fortsetzen-Aufruf nicht mehr: IDE, Manager oder ein anderes Skript verwenden.

Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.

Projektquelle: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; Funktion `PauseResumeScript`.

#### 4. ToggleManualPause

ToggleManualPause ändert ManualPaused unter einer Sperre; UpdateGate gibt den Lauf erst frei, wenn beide Pausenarten inaktiv sind.

Schaltet das manuelle Flag um; bedeutet nicht immer Fortsetzen. Manuelle und Verbindungsverlustpause sind unabhängig. Die erste hebt die zweite nicht auf; Zustand 2 nennt die Ursache nicht. Ein selbst pausiertes Skript erreicht seinen Fortsetzen-Aufruf nicht mehr: IDE, Manager oder ein anderes Skript verwenden.

Projektquelle: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; Funktion `ToggleManualPause`.

Betrifft nur diese Sitzung. Ein Editor-Tab ohne Ausführung ist kein aktiver Lauf. Stoppen löscht keine Datei und trennt keine Serververbindung.


## Beispiele

### Nach Namen umschalten

```vb
# Nach Namen umschalten
#
# Schaltet die manuelle Pause eines aktiven Laufs um und behält dessen Ausführungszustand.
#
# Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1
# läuft, 2 pausiert.

SUB Main()
    # MineOre ist ein beispielhafter Laufname. FindNamedRun liefert den ersten passenden Index oder
    # -1. Aus einem anderen Controller aufrufen; erneuter Aufruf schaltet die manuelle Pause zurück.
    # Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die
    # Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu
    # suchen und keinen Index über Wait hinweg behalten.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.PauseResumeScript(index)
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

- MineOre ist ein beispielhafter Laufname. FindNamedRun liefert den ersten passenden Index oder -1. Aus einem anderen Controller aufrufen; erneuter Aufruf schaltet die manuelle Pause zurück.
- Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.

### Nur einen laufenden Worker pausieren

```vb
# Nur einen laufenden Worker pausieren
#
# Schaltet die manuelle Pause eines aktiven Laufs um und behält dessen Ausführungszustand.
#
# Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1
# läuft, 2 pausiert.

SUB Main()
    # Die Prüfung = 1 wählt einen laufenden Worker. Zustand 2 ist keine Anweisung zum Fortsetzen:
    # Auch Verbindungsverlust kann die Ursache sein.
    # Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die
    # Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu
    # suchen und keinen Index über Wait hinweg behalten.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        If UO.GetScriptState(index) = 1 Then
            UO.PauseResumeScript(index)
        End If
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

- Die Prüfung = 1 wählt einen laufenden Worker. Zustand 2 ist keine Anweisung zum Fortsetzen: Auch Verbindungsverlust kann die Ursache sein.
- Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.

### Nach Quelldatei auswählen

```vb
# Nach Quelldatei auswählen
#
# Schaltet die manuelle Pause eines aktiven Laufs um und behält dessen Ausführungszustand.
#
# Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1
# läuft, 2 pausiert.

SUB Main()
    # Den absoluten Pfad ersetzen. FindFileRun ignoriert Groß-/Kleinschreibung und wählt den ersten
    # Lauf dieser Datei; mehrere Prozeduren können daraus laufen.
    # Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die
    # Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu
    # suchen und keinen Index über Wait hinweg behalten.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.PauseResumeScript(index)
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

- Den absoluten Pfad ersetzen. FindFileRun ignoriert Groß-/Kleinschreibung und wählt den ersten Lauf dieser Datei; mehrere Prozeduren können daraus laufen.
- Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.

---

[ru](API-UO-PauseResumeScript) · [en](API-UO-PauseResumeScript-en) · [uk](API-UO-PauseResumeScript-uk) · [de](API-UO-PauseResumeScript-de) · [fr](API-UO-PauseResumeScript-fr) · [it](API-UO-PauseResumeScript-it) · [es](API-UO-PauseResumeScript-es) · [zh-tw](API-UO-PauseResumeScript-zh-tw) · [ja](API-UO-PauseResumeScript-ja) · [ko](API-UO-PauseResumeScript-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
