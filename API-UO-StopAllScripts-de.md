# UO.StopAllScripts

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Stoppt alle Basic-Ausführungen dieser Sitzung einschließlich des aufrufenden Skripts.

## Genaue Syntax

```text
UO.StopAllScripts() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1 läuft, 2 pausiert.

## Verhalten

- Betrifft nur diese Sitzung. Ein Editor-Tab ohne Ausführung ist kein aktiver Lauf. Stoppen löscht keine Datei und trennt keine Serververbindung.
- Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.
- Keine Argumente. Bricht laufende und pausierte Ausführungen, vorbereitete Starts und wartende Neustarts ab. Auch der Aufrufer wird abgebrochen: notwendiges Speichern vor dem Aufruf erledigen. Andere Profile und Prozesse bleiben unberührt.

### Interne Funktionen: vom Aufruf zum Ergebnis

Dies sind echte C#-Methoden. FindNamedRun/FindFileRun sind normale Basic-Hilfsfunktionen und in den Beispielen vollständig definiert.

#### 1. ExecuteClientApiCompatibility

Der Dispatcher wandelt den Index in Integer und den Namen in String um, ruft die Brücke auf und liefert Unit.

Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1 läuft, 2 pausiert.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. StopAllScripts

Die Brücke leitet die Aktion an die Ausführungsverwaltung dieser Sitzung weiter.

Betrifft nur diese Sitzung. Ein Editor-Tab ohne Ausführung ist kein aktiver Lauf. Stoppen löscht keine Datei und trennt keine Serververbindung.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `StopAllScripts`.

#### 3. StopAll

Keine Argumente. Bricht laufende und pausierte Ausführungen, vorbereitete Starts und wartende Neustarts ab. Auch der Aufrufer wird abgebrochen: notwendiges Speichern vor dem Aufruf erledigen. Andere Profile und Prozesse bleiben unberührt.

Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.

Projektquelle: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; Funktion `StopAll`.

#### 4. TerminateProcedures

TerminateProcedures("all") verwirft laufende und vorbereitete Starts ohne Netzwerk-Disconnect.

Keine Argumente. Bricht laufende und pausierte Ausführungen, vorbereitete Starts und wartende Neustarts ab. Auch der Aufrufer wird abgebrochen: notwendiges Speichern vor dem Aufruf erledigen. Andere Profile und Prozesse bleiben unberührt.

Projektquelle: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; Funktion `TerminateProcedures`.

Betrifft nur diese Sitzung. Ein Editor-Tab ohne Ausführung ist kein aktiver Lauf. Stoppen löscht keine Datei und trennt keine Serververbindung.


## Beispiele

### Sofort alles stoppen

```vb
# Sofort alles stoppen
#
# Stoppt alle Basic-Ausführungen dieser Sitzung einschließlich des aufrufenden Skripts.
#
# Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1
# läuft, 2 pausiert.

SUB Main()
    # Die Klammern bleiben leer. Zuerst benötigte Daten speichern: Auch der Controller wird
    # gestoppt.
    # Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die
    # Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu
    # suchen und keinen Index über Wait hinweg behalten.

    UO.StopAllScripts()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Klammern bleiben leer. Zuerst benötigte Daten speichern: Auch der Controller wird gestoppt.
- Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.

### Bei Tod stoppen

```vb
# Bei Tod stoppen
#
# Stoppt alle Basic-Ausführungen dieser Sitzung einschließlich des aufrufenden Skripts.
#
# Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1
# läuft, 2 pausiert.

SUB Main()
    # Connected prüft den Weltbeitritt, Dead den Tod. Beide Bedingungen werden einmal geprüft.
    # Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die
    # Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu
    # suchen und keinen Index über Wait hinweg behalten.

    If UO.Connected() Then
        If UO.Dead() Then
            UO.StopAllScripts()
        End If
    End If
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Connected prüft den Weltbeitritt, Dead den Tod. Beide Bedingungen werden einmal geprüft.
- Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.

### Nach fünf Sekunden stoppen

```vb
# Nach fünf Sekunden stoppen
#
# Stoppt alle Basic-Ausführungen dieser Sitzung einschließlich des aufrufenden Skripts.
#
# Unit: kein Rückgabewert, kein Vergleich mit TRUE/1. GetScriptState separat lesen: 0 fehlt, 1
# läuft, 2 pausiert.

SUB Main()
    # 5000 sind Millisekunden für Wait, kein StopAllScripts-Parameter. Eine Controller-Pause kann
    # die Aktion verzögern; dies ist kein unabhängiger Timer.
    # Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die
    # Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu
    # suchen und keinen Index über Wait hinweg behalten.

    Dim delayMs = 5000
    UO.Wait(delayMs)
    UO.StopAllScripts()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 5000 sind Millisekunden für Wait, kein StopAllScripts-Parameter. Eine Controller-Pause kann die Aktion verzögern; dies ist kein unabhängiger Timer.
- Indizes verschieben sich, wenn andere Läufe enden. Mehrere Aufrufe sind nicht atomar. Die Beispiele setzen eine während der Auswahl unveränderte Liste voraus: Ziel vor jeder Aktion neu suchen und keinen Index über Wait hinweg behalten.

---

[ru](API-UO-StopAllScripts) · [en](API-UO-StopAllScripts-en) · [uk](API-UO-StopAllScripts-uk) · [de](API-UO-StopAllScripts-de) · [fr](API-UO-StopAllScripts-fr) · [it](API-UO-StopAllScripts-it) · [es](API-UO-StopAllScripts-es) · [zh-tw](API-UO-StopAllScripts-zh-tw) · [ja](API-UO-StopAllScripts-ja) · [ko](API-UO-StopAllScripts-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
