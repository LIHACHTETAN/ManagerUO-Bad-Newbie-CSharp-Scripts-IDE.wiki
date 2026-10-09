# UO.StopScript

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert den Abbruch eines aktiven, auch pausierten Laufs an. Damit wird die Ausführung beendet, nicht nur unterbrochen.

## Genaue Syntax

```text
UO.StopScript(ScriptIndex:Any) -> Unit
```

## Parameter

- `ScriptIndex` — ScriptIndex ist erforderlich: aktueller Index aus GetScriptsList, beginnend mit 0, 1, 2… Keine Seriennummer, kein Pfad und kein StartScript-Ergebnis. Negative oder nicht vorhandene Indizes ändern nichts.

## Rückgabewert

Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1 läuft, 2 pausiert.

## Verhalten

- Betrifft nur diese Sitzung. Ein Editor-Tab ohne Ausführung ist kein aktiver Lauf. Stoppen löscht keine Datei und trennt keine Serververbindung.
- Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.
- Kooperativer Abbruch: weckt die Pausenwartefunktion und wird von der Laufzeit geprüft. Bereits gesendete Serveraktionen werden nicht rückgängig gemacht. Der Lauf verschwindet sofort aus der aktiven Liste, auch wenn die Bereinigung noch läuft. Sein alter Index kann schon einen anderen Lauf bezeichnen.

### Interne Funktionen: vom Aufruf zum Ergebnis

Dies sind echte C#-Methoden. FindNamedRun/FindFileRun sind normale Basic-Hilfsfunktionen und in den Beispielen vollständig definiert.

#### 1. ExecuteClientApiCompatibility

Der Dispatcher wandelt den Index in Integer und den Namen in String um, ruft die Brücke auf und liefert Unit.

Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1 läuft, 2 pausiert.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. StopScript

Die Brücke leitet die Aktion an die Ausführungsverwaltung dieser Sitzung weiter.

Betrifft nur diese Sitzung. Ein Editor-Tab ohne Ausführung ist kein aktiver Lauf. Stoppen löscht keine Datei und trennt keine Serververbindung.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `StopScript`.

#### 3. StopScript

Kooperativer Abbruch: weckt die Pausenwartefunktion und wird von der Laufzeit geprüft. Bereits gesendete Serveraktionen werden nicht rückgängig gemacht. Der Lauf verschwindet sofort aus der aktiven Liste, auch wenn die Bereinigung noch läuft. Sein alter Index kann schon einen anderen Lauf bezeichnen.

Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.

Projektquelle: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; Funktion `StopScript`.

#### 4. TryStop

TryStop fordert den Abbruch an und öffnet PauseGate, damit ein pausierter Lauf enden kann.

Kooperativer Abbruch: weckt die Pausenwartefunktion und wird von der Laufzeit geprüft. Bereits gesendete Serveraktionen werden nicht rückgängig gemacht. Der Lauf verschwindet sofort aus der aktiven Liste, auch wenn die Bereinigung noch läuft. Sein alter Index kann schon einen anderen Lauf bezeichnen.

Projektquelle: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; Funktion `TryStop`.

Betrifft nur diese Sitzung. Ein Editor-Tab ohne Ausführung ist kein aktiver Lauf. Stoppen löscht keine Datei und trennt keine Serververbindung.


## Beispiele

### Eine Prozedur stoppen

```vb
# Eine Prozedur stoppen
#
# Fordert den Abbruch eines aktiven, auch pausierten Laufs an. Damit wird die Ausführung
# beendet, nicht nur unterbrochen.
#
# Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1
# läuft, 2 pausiert.

SUB Main()
    # MineOre bezeichnet den Lauf. -1 wird nicht übergeben; der alte Index wird nach StopScript
    # nicht wiederverwendet.
    # Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die
    # Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu
    # suchen und keinen Index über Wait hinweg behalten.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.StopScript(index)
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

- MineOre bezeichnet den Lauf. -1 wird nicht übergeben; der alte Index wird nach StopScript nicht wiederverwendet.
- Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.

### Einen pausierten Lauf abbrechen

```vb
# Einen pausierten Lauf abbrechen
#
# Fordert den Abbruch eines aktiven, auch pausierten Laufs an. Damit wird die Ausführung
# beendet, nicht nur unterbrochen.
#
# Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1
# läuft, 2 pausiert.

SUB Main()
    # Zustand 2 bedeutet Pause. StopScript beendet den Lauf statt ihn fortzusetzen; andere Aufgaben
    # laufen weiter.
    # Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die
    # Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu
    # suchen und keinen Index über Wait hinweg behalten.

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        If UO.GetScriptState(index) = 2 Then
            UO.StopScript(index)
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

- Zustand 2 bedeutet Pause. StopScript beendet den Lauf statt ihn fortzusetzen; andere Aufgaben laufen weiter.
- Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.

### Lauf einer bestimmten Datei stoppen

```vb
# Lauf einer bestimmten Datei stoppen
#
# Fordert den Abbruch eines aktiven, auch pausierten Laufs an. Damit wird die Ausführung
# beendet, nicht nur unterbrochen.
#
# Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1
# läuft, 2 pausiert.

SUB Main()
    # Der absolute Pfad wählt den ersten aktiven Lauf. Die Datei wird weder gelöscht noch werden
    # alle ihre Prozeduren gestoppt.
    # Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die
    # Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu
    # suchen und keinen Index über Wait hinweg behalten.

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.StopScript(index)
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

- Der absolute Pfad wählt den ersten aktiven Lauf. Die Datei wird weder gelöscht noch werden alle ihre Prozeduren gestoppt.
- Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.

---

[ru](API-UO-StopScript) · [en](API-UO-StopScript-en) · [uk](API-UO-StopScript-uk) · [de](API-UO-StopScript-de) · [fr](API-UO-StopScript-fr) · [it](API-UO-StopScript-it) · [es](API-UO-StopScript-es) · [zh-tw](API-UO-StopScript-zh-tw) · [ja](API-UO-StopScript-ja) · [ko](API-UO-StopScript-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
