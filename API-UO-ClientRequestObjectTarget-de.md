# UO.ClientRequestObjectTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Öffnet ein lokales Fadenkreuz zur manuellen Auswahl eines Gegenstands oder Charakters.

## Genaue Syntax

```text
UO.ClientRequestObjectTarget() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.

## Verhalten

- Das vorherige Ergebnis dieses runtime wird zurückgesetzt. Der Befehl kehrt sofort zurück, ohne auf einen Klick zu warten.
- Das Ergebnis wird über ClientTargetResponse nach WaitForClientTargetResponse oder ClientTargetResponsePresent gelesen.
- Durch das Stoppen einer laufenden Prozedur wird der zu ihr gehörende Bereich im nächsten Frame entfernt. Wenn der Cursor bereits durch eine andere Anfrage ersetzt wurde, ist der Abbruch davon nicht betroffen.
- Ein Fadenkreuz der Client-Schnittstelle kann nicht gleichzeitig für zwei unabhängige manuelle Auswahlen verwendet werden. Starten Sie keine neue Anfrage, bis die vorherige bearbeitet wurde.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Öffnet ein lokales Fadenkreuz zur manuellen Auswahl eines Gegenstands oder Charakters. Zu diesem Zeitpunkt werden `RequestClientTarget` aufgerufen. Das vorherige Ergebnis dieses runtime wird zurückgesetzt. Der Befehl kehrt sofort zurück, ohne auf einen Klick zu warten. Das Ergebnis wird über ClientTargetResponse nach WaitForClientTargetResponse oder ClientTargetResponsePresent gelesen. Durch das Stoppen einer laufenden Prozedur wird der zu ihr gehörende Bereich im nächsten Frame entfernt. Wenn der Cursor bereits durch eine andere Anfrage ersetzt wurde, ist der Abbruch davon nicht betroffen. Ein Fadenkreuz der Client-Schnittstelle kann nicht gleichzeitig für zwei unabhängige manuelle Auswahlen verwendet werden. Starten Sie keine neue Anfrage, bis die vorherige bearbeitet wurde.

```csharp
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. RequestClientTarget

Die `RequestClientTarget`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `ReleaseObjectSelection` aufgerufen.

```csharp
public void RequestClientTarget(bool tileTarget)
        {
            int request = Interlocked.Increment(ref _clientTargetRequest);
            _clientTargetResponsePresent = false;
            _clientTargetResponse = Array.Empty<int>();
            Invoke(() =>
            {
                _clientTargetCancellation.Unregister();
                Action<GameObject> callback = target =>
                {
                    if (request != Volatile.Read(ref _clientTargetRequest))
                        return;
                    _clientTargetCancellation.Unregister();
                    if (target == null || (!tileTarget && !(target is Entity)))
                        _clientTargetResponse = Array.Empty<int>();
                    else
                    {
                        int serial = target is Entity entity ? (int)entity.Serial : 0;
                        _clientTargetResponse = new[] { serial, (int)target.Graphic, target.X, target.Y, target.Z };
                    }
                    _clientTargetResponsePresent = true;
                };
                _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral);
                // Cancellation may run on a worker thread. Queue ownership-checked
                // cleanup without waiting for the game thread or clearing a newer cursor.
                _clientTargetCancellation = _cancellationToken.Register(
                    () => _manager.ReleaseObjectSelection(callback));
            });
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `RequestClientTarget`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das tatsächliche Ergebnis Unit nicht.


## Beispiele

### Wählen Sie einen Gegenstand oder Charakter aus

```vb
# Wählen Sie einen Gegenstand oder Charakter aus
#
# Öffnet ein lokales Fadenkreuz zur manuellen Auswahl eines Gegenstands oder Charakters.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false,
# serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das
# tatsächliche Ergebnis Unit nicht.

SUB Main()
    # 5000 – Klick-Wartezeitüberschreitung in Millisekunden. Die neue Abfrage setzt das vorherige
    # Ergebnis zurück.
    # Ein Array aus fünf Feldern zeigt das ausgewählte Objekt an. result[0] – serial, nicht type.

    # 5000 – Klick-Wartezeitüberschreitung in Millisekunden. Die neue Abfrage setzt das vorherige Ergebnis zurück.
    UO.ClientRequestObjectTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Serial: ' + UO.Int2Hex(result[0]))
        ELSE
            UO.Print('Selection cancelled')
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 5000 – Klick-Wartezeitüberschreitung in Millisekunden. Die neue Abfrage setzt das vorherige Ergebnis zurück.
- Ein Array aus fünf Feldern zeigt das ausgewählte Objekt an. result[0] – serial, nicht type.

### Koordinaten der ausgewählten Kachel lesen

```vb
# Koordinaten der ausgewählten Kachel lesen
#
# Öffnet ein lokales Fadenkreuz zur manuellen Auswahl eines Gegenstands oder Charakters.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false,
# serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das
# tatsächliche Ergebnis Unit nicht.

SUB Main()
    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. Das Weltplättchen serial result[0] ist gleich
    # 0.
    # Typ, Koordinaten und serial sind separate Felder. In diesem Array gibt es keinen statischen
    # Layer-Index.

    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. Das Weltplättchen serial result[0] ist gleich 0.
    UO.ClientRequestTileTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Type: ' + UO.Int2Hex(result[1]))
            UO.Print(STR(result[2]) + ',' + STR(result[3]) + ',' + STR(result[4]))
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. Das Weltplättchen serial result[0] ist gleich 0.
- Typ, Koordinaten und serial sind separate Felder. In diesem Array gibt es keinen statischen Layer-Index.

### Abbrechen ist eine Antwort, aber kein Objekt

```vb
# Abbrechen ist eine Antwort, aber kein Objekt
#
# Öffnet ein lokales Fadenkreuz zur manuellen Auswahl eines Gegenstands oder Charakters.
#
# Unit – Es gibt keinen Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false,
# serial oder type verwenden. Die Metadaten Any für kompatible Formulare verändern das
# tatsächliche Ergebnis Unit nicht.

SUB Main()
    # CancelTarget bricht die lokale Auswahl ab; callback gibt ein leeres Ergebnis zurück.
    # ClientTargetResponsePresent ergibt 1, aber die Länge des Arrays ist 0. Greifen Sie nicht auf
    # result[0] zu, ohne die Länge zu überprüfen.

    # CancelTarget bricht die lokale Auswahl ab; callback gibt ein leeres Ergebnis zurück.
    UO.ClientRequestObjectTarget()
    UO.CancelTarget()
    IF UO.ClientTargetResponsePresent() THEN
        VAR result = UO.ClientTargetResponse()
        UO.Print('Fields: ' + STR(GetArrayLength(result)))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- CancelTarget bricht die lokale Auswahl ab; callback gibt ein leeres Ergebnis zurück.
- ClientTargetResponsePresent ergibt 1, aber die Länge des Arrays ist 0. Greifen Sie nicht auf result[0] zu, ohne die Länge zu überprüfen.

---

[ru](API-UO-ClientRequestObjectTarget) · [en](API-UO-ClientRequestObjectTarget-en) · [uk](API-UO-ClientRequestObjectTarget-uk) · [de](API-UO-ClientRequestObjectTarget-de) · [fr](API-UO-ClientRequestObjectTarget-fr) · [it](API-UO-ClientRequestObjectTarget-it) · [es](API-UO-ClientRequestObjectTarget-es) · [zh-tw](API-UO-ClientRequestObjectTarget-zh-tw) · [ja](API-UO-ClientRequestObjectTarget-ja) · [ko](API-UO-ClientRequestObjectTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
