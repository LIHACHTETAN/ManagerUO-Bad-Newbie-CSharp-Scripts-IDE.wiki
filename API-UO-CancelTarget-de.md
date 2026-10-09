# UO.CancelTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Bricht den aktiven Cursor ab und löscht vorbereitete Fadenkreuzantworten.

## Genaue Syntax

```text
UO.CancelTarget() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

## Verhalten

- Bereits an den Server gesendete Antworten werden nicht zurückgerufen.
- Lokaler callback-Bereich wird abgebrochen; Für ein aktives Serverziel wird eine Zielstornierung gesendet.
- Die Warteschlange ist dem Client gemeinsam: Ihre Löschung gilt für die vorbereiteten Antworten aller Prozeduren.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. CancelTarget

Bricht den aktiven Cursor ab und löscht vorbereitete Fadenkreuzantworten. Fehlerzweige werfen NativeSubrutineException: Bedingungen sind im Code angegeben. Bereits an den Server gesendete Antworten werden nicht zurückgerufen. Lokales callback-Visier wird abgesagt; Für ein aktives Serverziel wird eine Zielstornierung gesendet. Die Warteschlange ist dem Client gemeinsam: Ihre Löschung gilt für die vorbereiteten Antworten aller Prozeduren.

```csharp
else CancelTarget();
                    break;
                case "unsetcatchbag": UnsetReceivingContainer(); break;
                case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
                case "boxhack":
                case "fixtalk":
                case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
                case "shutdownwindows":
                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
                default:
                    throw new NativeSubrutineException($"{name}: unknown or unregistered legacy API route.");
            }
            return InjectionValue.Unit;
        }

        private static bool LegacyListEntryMatches(string entry, IReadOnlyList<InjectionValue> expected,
            bool valueStartsWithListName = true)
        {
            string[] fields = (entry ?? string.Empty).Split('|');
            if (expected == null || expected.Count == 0)
                return true;
            int offset = valueStartsWithListName ? 0 : 1;
            if (fields.Length < expected.Count + offset)
                return false;
            for (int index = 0; index < expected.Count; index++)
                if (!fields[index + offset].Equals(expected[index].ToString(),
                        StringComparison.OrdinalIgnoreCase))
                    return false;
            return true;
        }

        public void WaitGump(string triggerId)
        {
            string text = (triggerId ?? string.Empty).Trim();
            if (text.Contains('|') || text.Contains(','))
            {
                InjectionValue[] chain = text.Split(new[] { '|', ',' }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `CancelTarget`.

#### 2. CancelTarget

Die `CancelTarget`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetWaitTargetQueue`, `IsTargeting` und `CancelTarget` aufgerufen.

```csharp
public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
            else
                SystemMessage("Error: no target to cancel");
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `CancelTarget`.

#### 3. GetWaitTargetQueue

Die `GetWaitTargetQueue`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `GetPendingTargetSerials` aufgerufen.

```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetWaitTargetQueue`.

#### 4. IsTargeting

Die `IsTargeting`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `IsTargeting`.

#### 5. CancelTarget

Die `CancelTarget`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `ClearPendingTargets` aufgerufen.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CancelTarget`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.


## Beispiele

### Präparat entfernen

```vb
# Präparat entfernen
#
# Bricht den aktiven Cursor ab und löscht vorbereitete Fadenkreuzantworten.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false,
# serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das
# tatsächliche Ergebnis Unit nicht.

SUB Main()
    # Es gibt keine Argumente.
    # Die ausstehende Antwort auf self wird gelöscht.

    # Es gibt keine Argumente.
    UO.WaitTargetSelf()
    UO.CancelTarget()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente.
- Die ausstehende Antwort auf self wird gelöscht.

### Ersetzen Sie einen zuvor vorbereiteten Punkt

```vb
# Ersetzen Sie einen zuvor vorbereiteten Punkt
#
# Bricht den aktiven Cursor ab und löscht vorbereitete Fadenkreuzantworten.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false,
# serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das
# tatsächliche Ergebnis Unit nicht.

SUB Main()
    # 1445/1690/0 ist ein Beispiel für einen neuen Punkt in der Welt.
    # Alte Antworten werden entfernt, bevor ein neues Ziel festgelegt wird.

    # 1445/1690/0 ist ein Beispiel für einen neuen Punkt in der Welt.
    UO.CancelTarget()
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
# Bricht den aktiven Cursor ab und löscht vorbereitete Fadenkreuzantworten.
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
        UO.CancelTarget()
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- WAIT=1000 ms ist eine Einschränkung dieses Beispiels.
- Die verbleibende Warteschlange wird überprüft, nicht der Erfolg des Skills. Wenn kein Server-Fadenkreuz vorhanden ist, erhält der nächste fremde Befehl nicht die alte Antwort.

---

[ru](API-UO-CancelTarget) · [en](API-UO-CancelTarget-en) · [uk](API-UO-CancelTarget-uk) · [de](API-UO-CancelTarget-de) · [fr](API-UO-CancelTarget-fr) · [it](API-UO-CancelTarget-it) · [es](API-UO-CancelTarget-es) · [zh-tw](API-UO-CancelTarget-zh-tw) · [ja](API-UO-CancelTarget-ja) · [ko](API-UO-CancelTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
