# UO.CastToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Platziert ein wartendes Objekt als Ziel und sendet einen Zauber mit Namen oder Nummer ID.

## Genaue Syntax

```text
UO.CastToObject(SpellName:Any, ObjID:Any) -> Any
```

## Parameter

- `SpellName` — String mit dem Zaubernamen, einschließlich underscore anstelle eines Leerzeichens, oder die Zahl ID für bridge.Cast.
- `ObjID` — Serial-Objekt oder unterstützter Name self/backpack/lasttarget/gespeichertes Objekt; Numerische Zeichenfolgen und 0x-Zeichenfolgen sind von runtime zulässig.

## Rückgabewert

Integer/logisches Ergebnis 1 – der Client hat die Anfrage akzeptiert Cast; 0 – Anfrage abgelehnt. Der Erfolg des Zaubers wird vom Server nicht bestätigt.

## Verhalten

- Die Zeichenfolgenform geht durch CastAtTarget; Die numerische Form lautet WaitTargetObject, dann bridge.Cast. Wenn Cast fehlschlägt, wird das ausstehende Ziel abgebrochen. Nach der Annahme wird ticksSpell aktualisiert.
- Bridge lehnt nicht positives spellId, keine Verbindung und totes Zeichen ab. Der Timer markiert das Senden, nicht das Ende des Wurfs; Das Ergebnis der Auswirkung auf das Objekt hängt vom Server ab.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Platziert ein wartendes Objekt als Ziel und sendet einen Zauber mit Namen oder Nummer ID. Zu diesem Zeitpunkt werden `Cast` und `CancelTarget` aufgerufen. Die Zeichenfolgenform geht durch CastAtTarget; Die numerische Form lautet WaitTargetObject, dann bridge.Cast. Wenn Cast fehlschlägt, wird das ausstehende Ziel abgebrochen. Nach der Annahme wird ticksSpell aktualisiert. Bridge lehnt nicht positives spellId, keine Verbindung und totes Zeichen ab. Der Timer markiert das Senden, nicht das Ende des Wurfs; Das Ergebnis der Auswirkung auf das Objekt hängt vom Server ab.

```csharp
case "casttoobject":
                    if (arguments[0].Kind == InjectionValueKind.String)
                        return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;

                    WaitTargetObject(Arg(1));
                    int castAccepted = bridge.Cast(Arg(0));
                    if (castAccepted != 0)
                    {
                        ticksSpell = Timer();
                        return InjectionValue.True;
                    }

                    bridge.CancelTarget();
                    return InjectionValue.False;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. CastAtTarget

Die `CastAtTarget`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Cast` aufgerufen.

```csharp
return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;

                    WaitTargetObject(Arg(1));
                    int castAccepted = bridge.Cast(Arg(0));
                    if (castAccepted != 0)
                    {
                        ticksSpell = Timer();
                        return InjectionValue.True;
                    }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `CastAtTarget`.

#### 3. CastAtTarget

Die `CastAtTarget`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `Cast` und `CancelTarget` aufgerufen.

```csharp
private int CastAtTarget(InjectionValue spellName, InjectionValue target)
        {
            var spellId = ConvertSpellName((string)spellName);
            if (!spellId.HasValue)
            {
                SystemMessage("Unknown spell name");
                return 0;
            }

            int targetSerial = GetObject(target);
            if (targetSerial <= 0)
            {
                SystemMessage("UO.Cast: invalid target.");
                return 0;
            }

            // The target cursor must be prepared before ClassicUO sends the cast.
            // Fast shards can return the cursor immediately, so queuing it after
            // Cast would intermittently miss the target.
            WaitTargetObject(targetSerial);
            int accepted = bridge.Cast(spellId.Value);
            if (accepted != 0)
                ticksSpell = Timer();
            else
                bridge.CancelTarget();
            return accepted;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `CastAtTarget`.

#### 4. Timer

Die `Timer`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Timer`.

#### 5. WaitTargetObject

Die `WaitTargetObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitTargetObject`.

#### 6. WaitTargetObject

Die `WaitTargetObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `WaitTargetObject` aufgerufen.

```csharp
public void WaitTargetObject(int id)
        {
            bridge.WaitTargetObject(id);
            ticksTarget = Timer();
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitTargetObject`.

#### 7. WaitTargetObject

Die `WaitTargetObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitTargetObject`.

#### 8. WaitTargetObject

Die `WaitTargetObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `WaitTargetObject` aufgerufen.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            bridge.WaitTargetObject(id1, id2);
            ticksTarget = Timer();
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitTargetObject`.

#### 9. Cast

Die `Cast`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int Cast(int spellId)
        {
            if (spellId <= 0 || IsOnline() == 0 || Dead() != 0)
                return 0;
            Invoke(() => GameActions.CastSpell(ToClassicUOCastIndex(spellId)));
            return 1;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Cast`.

#### 10. CancelTarget

Die `CancelTarget`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `ClearPendingTargets` aufgerufen.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CancelTarget`.

#### 11. WaitTargetObject

Die `WaitTargetObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `QueueTarget` aufgerufen.

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WaitTargetObject`.

#### 12. WaitTargetObject

Die `WaitTargetObject`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `QueueTarget` aufgerufen.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WaitTargetObject`.

Ergebnis des externen Befehls: Integer/logisches Ergebnis 1 – der Client hat die Anfrage akzeptiert Cast; 0 – Anfrage abgelehnt. Der Erfolg des Zaubers wird vom Server nicht bestätigt.


## Beispiele

### Gönnen Sie sich etwas

```vb
# Gönnen Sie sich etwas
#
# Platziert ein wartendes Objekt als Ziel und sendet einen Zauber mit Namen oder Nummer ID.
#
# Integer/logisches Ergebnis 1 – der Client hat die Anfrage akzeptiert Cast; 0 – Anfrage
# abgelehnt. Der Erfolg des Zaubers wird vom Server nicht bestätigt.

SUB Main()
    # Heal macht self zum Ziel des nächsten Servercursors.

    # Heal macht self zum Ziel des nächsten Servercursors.
    VAR accepted = UO.CastToObject('Heal', 'self')
    UO.Print(STR(accepted))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Heal macht self zum Ziel des nächsten Servercursors.

### Numerisch ID

```vb
# Numerisch ID
#
# Platziert ein wartendes Objekt als Ziel und sendet einen Zauber mit Namen oder Nummer ID.
#
# Integer/logisches Ergebnis 1 – der Client hat die Anfrage akzeptiert Cast; 0 – Anfrage
# abgelehnt. Der Erfolg des Zaubers wird vom Server nicht bestätigt.

SUB Main()
    # Die numerische Form übergibt ID 4 an den Client; 1 bedeutet das Senden einer Anfrage.

    # Die numerische Form übergibt ID 4 an den Client; 1 bedeutet das Senden einer Anfrage.
    VAR accepted = UO.CastToObject(4, UO.Self())
    UO.Print(STR(accepted))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die numerische Form übergibt ID 4 an den Client; 1 bedeutet das Senden einer Anfrage.

### Ausgewähltes Objekt prüfen

```vb
# Ausgewähltes Objekt prüfen
#
# Platziert ein wartendes Objekt als Ziel und sendet einen Zauber mit Namen oder Nummer ID.
#
# Integer/logisches Ergebnis 1 – der Client hat die Anfrage akzeptiert Cast; 0 – Anfrage
# abgelehnt. Der Erfolg des Zaubers wird vom Server nicht bestätigt.

SUB Main()
    # Die Überprüfung der lokalen Existenz hilft, die Verwendung fehlender lasttarget zu vermeiden.

    # Die Überprüfung der lokalen Existenz hilft, die Verwendung fehlender lasttarget zu vermeiden.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        VAR accepted = UO.CastToObject('Greater Heal', target)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Überprüfung der lokalen Existenz hilft, die Verwendung fehlender lasttarget zu vermeiden.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastToObject) · [en](API-UO-CastToObject-en) · [uk](API-UO-CastToObject-uk) · [de](API-UO-CastToObject-de) · [fr](API-UO-CastToObject-fr) · [it](API-UO-CastToObject-it) · [es](API-UO-CastToObject-es) · [zh-tw](API-UO-CastToObject-zh-tw) · [ja](API-UO-CastToObject-ja) · [ko](API-UO-CastToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
