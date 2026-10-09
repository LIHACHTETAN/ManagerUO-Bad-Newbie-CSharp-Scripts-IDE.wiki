# UO.CancelWaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Löscht vorbereitete Fadenkreuzantworten.

## Genaue Syntax

```text
UO.CancelWaitTarget() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

## Verhalten

- Bereits an den Server gesendete Antworten werden nicht zurückgerufen.
- Der geöffnete Cursor bleibt aktiv; es kann später manuell bearbeitet werden.
- Die Warteschlange ist dem Client gemeinsam: Ihre Löschung gilt für die vorbereiteten Antworten aller Prozeduren.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Löscht vorbereitete Fadenkreuzantworten. Zu diesem Zeitpunkt werden `CancelWaitTarget` aufgerufen. Bereits an den Server gesendete Antworten werden nicht zurückgerufen. Der geöffnete Cursor bleibt aktiv; es kann später manuell bearbeitet werden. Die Warteschlange ist dem Client gemeinsam: Ihre Löschung gilt für die vorbereiteten Antworten aller Prozeduren.

```csharp
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. CancelWaitTarget

Die `CancelWaitTarget`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void CancelWaitTarget() => Invoke(_manager.ClearPendingTargets);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CancelWaitTarget`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.


## Beispiele

### Präparat entfernen

```vb
# Präparat entfernen
#
# Löscht vorbereitete Fadenkreuzantworten.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false,
# serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das
# tatsächliche Ergebnis Unit nicht.

SUB Main()
    # Es gibt keine Argumente.
    # Die ausstehende Antwort auf self wird gelöscht.

    # Es gibt keine Argumente.
    UO.WaitTargetSelf()
    UO.CancelWaitTarget()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente.
- Die ausstehende Antwort auf self wird gelöscht.

### Ersetzen Sie einen zuvor vorbereiteten Punkt

```vb
# Ersetzen Sie einen zuvor vorbereiteten Punkt
#
# Löscht vorbereitete Fadenkreuzantworten.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false,
# serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das
# tatsächliche Ergebnis Unit nicht.

SUB Main()
    # 1445/1690/0 ist ein Beispiel für einen neuen Punkt in der Welt.
    # Alte Antworten werden entfernt, bevor ein neues Ziel festgelegt wird.

    # 1445/1690/0 ist ein Beispiel für einen neuen Punkt in der Welt.
    UO.CancelWaitTarget()
    UO.WaitTargetXYZ(1445, 1690, 0)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 1445/1690/0 ist ein Beispiel für einen neuen Punkt in der Welt.
- Alte Antworten werden entfernt, bevor ein neues Ziel festgelegt wird.

### Nach Zeitüberschreitung ablehnen

```vb
# Nach Zeitüberschreitung ablehnen
#
# Löscht vorbereitete Fadenkreuzantworten.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false,
# serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das
# tatsächliche Ergebnis Unit nicht.

SUB Main()
    # WAIT=1000 ms ist eine Einschränkung dieses Beispiels.
    # Die verbleibende Warteschlange wird überprüft, nicht der Erfolg des Skills. Wenn kein
    # Server-Fadenkreuz vorhanden ist, erhält der nächste fremde Befehl nicht die alte Antwort.

    # WAIT=1000 ms ist eine Einschränkung dieses Beispiels.
    UO.WaitTargetSelf()
    UO.UseSkill('Anatomy')
    WAIT(1000)
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- WAIT=1000 ms ist eine Einschränkung dieses Beispiels.
- Die verbleibende Warteschlange wird überprüft, nicht der Erfolg des Skills. Wenn kein Server-Fadenkreuz vorhanden ist, erhält der nächste fremde Befehl nicht die alte Antwort.

---

[ru](API-UO-CancelWaitTarget) · [en](API-UO-CancelWaitTarget-en) · [uk](API-UO-CancelWaitTarget-uk) · [de](API-UO-CancelWaitTarget-de) · [fr](API-UO-CancelWaitTarget-fr) · [it](API-UO-CancelWaitTarget-it) · [es](API-UO-CancelWaitTarget-es) · [zh-tw](API-UO-CancelWaitTarget-zh-tw) · [ja](API-UO-CancelWaitTarget-ja) · [ko](API-UO-CancelWaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
