# UO.SetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ändert die Regel für Skripte, anzuhalten, wenn die Verbindung unterbrochen wird.

## Genaue Syntax

```text
UO.SetPauseScriptOnDisconnectStatus(Value:Any) -> Unit
```

## Parameter

- `Value` — 0 schaltet sich aus; Jede Ganzzahl ungleich Null enthält.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- SetPauseScriptOnDisconnectStatus setzt _manager.PauseScriptsOnDisconnect = enabled != 0. Bereits laufende Skripte erhalten hier nicht den Befehl PauseResumeScript.
- Ändert die Client-Einstellung. Der Wert ist nicht das Ergebnis eines Verbindungstests und bestätigt nicht die Verarbeitung durch den Server.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Ändert die Regel für Skripte, anzuhalten, wenn die Verbindung unterbrochen wird.

SetPauseScriptOnDisconnectStatus setzt _manager.PauseScriptsOnDisconnect = enabled != 0. Bereits laufende Skripte erhalten hier nicht den Befehl PauseResumeScript.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. SetPauseScriptOnDisconnectStatus

SetPauseScriptOnDisconnectStatus setzt _manager.PauseScriptsOnDisconnect = enabled != 0. Bereits laufende Skripte erhalten hier nicht den Befehl PauseResumeScript.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetPauseScriptOnDisconnectStatus`.

Ändert die Client-Einstellung. Der Wert ist nicht das Ergebnis eines Verbindungstests und bestätigt nicht die Verarbeitung durch den Server.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Ändert die Regel für Skripte, anzuhalten, wenn die Verbindung unterbrochen wird.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert die Regel für Skripte, anzuhalten, wenn die Verbindung unterbrochen wird.

    # Ändert die Regel für Skripte, anzuhalten, wenn die Verbindung unterbrochen wird.
    UO.SetPauseScriptOnDisconnectStatus(1)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert die Regel für Skripte, anzuhalten, wenn die Verbindung unterbrochen wird.

### Explizite Option

```vb
# Explizite Option
#
# Ändert die Regel für Skripte, anzuhalten, wenn die Verbindung unterbrochen wird.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # SetPauseScriptOnDisconnectStatus setzt _manager.PauseScriptsOnDisconnect = enabled != 0. Schon
    # Laufende Skripte erhalten hier nicht den Befehl PauseResumeScript.

    # SetPauseScriptOnDisconnectStatus setzt _manager.PauseScriptsOnDisconnect = enabled != 0. Bereits laufende Skripte erhalten hier nicht den Befehl PauseResumeScript.
    UO.SetPauseScriptOnDisconnectStatus(0)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- SetPauseScriptOnDisconnectStatus setzt _manager.PauseScriptsOnDisconnect = enabled != 0. Bereits laufende Skripte erhalten hier nicht den Befehl PauseResumeScript.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Ändert die Regel für Skripte, anzuhalten, wenn die Verbindung unterbrochen wird.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert die Client-Einstellung. Der Wert ist nicht das Ergebnis eines Verbindungstests und ist es auch nicht
    # bestätigt die Verarbeitung durch den Server.

    # Ändert die Client-Einstellung. Der Wert ist nicht das Ergebnis eines Verbindungstests und bestätigt nicht die Verarbeitung durch den Server.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode wird als separates Argument übergeben
    UO.SetPauseScriptOnDisconnectStatus(mode)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert die Client-Einstellung. Der Wert ist nicht das Ergebnis eines Verbindungstests und bestätigt nicht die Verarbeitung durch den Server.

---

[ru](API-UO-SetPauseScriptOnDisconnectStatus) · [en](API-UO-SetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-SetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-SetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-SetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-SetPauseScriptOnDisconnectStatus-it) · [es](API-UO-SetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-SetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-SetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-SetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
