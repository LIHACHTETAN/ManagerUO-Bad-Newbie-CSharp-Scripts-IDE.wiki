# UO.CastToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Posiziona un oggetto bersaglio in attesa e invia un incantesimo per nome o numero ID.

## Sintassi esatta

```text
UO.CastToObject(SpellName:Any, ObjID:Any) -> Any
```

## Parametri

- `SpellName` — String con il nome dell'incantesimo, incluso underscore invece di uno spazio, o il numerico ID per bridge.Cast.
- `ObjID` — Oggetto Serial o nome supportato self/backpack/lasttarget/oggetto salvato; stringhe numeriche e stringhe 0x sono consentite da runtime.

## Restituisce

Integer/risultato logico 1 - il client ha accettato la richiesta Cast; 0 - richiesta respinta. Il successo dell'incantesimo non è confermato dal server.

## Comportamento

- La forma della stringa passa attraverso CastAtTarget; la forma numerica mette WaitTargetObject, poi bridge.Cast. Se Cast fallisce, il target in sospeso viene annullato. Dopo l'accettazione, ticksSpell viene aggiornato.
- Bridge rifiuta spellId non positivo, nessuna connessione e carattere morto. Il timer segna l'invio, non la fine del cast; il risultato dell'impatto sull'oggetto dipende dal server.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Posiziona un oggetto bersaglio in attesa e invia un incantesimo per nome o numero ID. In questa fase vengono chiamati `Cast`, `CancelTarget`. La forma della stringa passa attraverso CastAtTarget; la forma numerica mette WaitTargetObject, poi bridge.Cast. Se Cast fallisce, il target in sospeso viene annullato. Dopo l'accettazione, ticksSpell viene aggiornato. Bridge rifiuta spellId non positivo, nessuna connessione e carattere morto. Il timer segna l'invio, non la fine del cast; il risultato dell'impatto sull'oggetto dipende dal server.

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

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. CastAtTarget

Il metodo `CastAtTarget` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Cast`.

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

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `CastAtTarget`.

#### 3. CastAtTarget

Il metodo `CastAtTarget` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Cast`, `CancelTarget`.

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

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `CastAtTarget`.

#### 4. Timer

Il metodo `Timer` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Timer`.

#### 5. WaitTargetObject

Il metodo `WaitTargetObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetObject`.

#### 6. WaitTargetObject

Il metodo `WaitTargetObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `WaitTargetObject`.

```csharp
public void WaitTargetObject(int id)
        {
            bridge.WaitTargetObject(id);
            ticksTarget = Timer();
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetObject`.

#### 7. WaitTargetObject

Il metodo `WaitTargetObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetObject`.

#### 8. WaitTargetObject

Il metodo `WaitTargetObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `WaitTargetObject`.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            bridge.WaitTargetObject(id1, id2);
            ticksTarget = Timer();
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetObject`.

#### 9. Cast

Il metodo `Cast` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int Cast(int spellId)
        {
            if (spellId <= 0 || IsOnline() == 0 || Dead() != 0)
                return 0;
            Invoke(() => GameActions.CastSpell(ToClassicUOCastIndex(spellId)));
            return 1;
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Cast`.

#### 10. CancelTarget

Il metodo `CancelTarget` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `ClearPendingTargets`.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CancelTarget`.

#### 11. WaitTargetObject

Il metodo `WaitTargetObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `QueueTarget`.

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WaitTargetObject`.

#### 12. WaitTargetObject

Il metodo `WaitTargetObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `QueueTarget`.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WaitTargetObject`.

Risultato del comando esterno: Integer/risultato logico 1 - il client ha accettato la richiesta Cast; 0 - richiesta respinta. Il successo dell'incantesimo non è confermato dal server.


## Esempi

### Concedetevi

```vb
# Concedetevi
#
# Posiziona un oggetto bersaglio in attesa e invia un incantesimo per nome o numero ID.
#
# Integer/risultato logico 1 - il client ha accettato la richiesta Cast; 0 - richiesta respinta.
# Il successo dell'incantesimo non è confermato dal server.

SUB Main()
    # Heal rende self la destinazione del successivo cursore del server.

    # Heal rende self la destinazione del successivo cursore del server.
    VAR accepted = UO.CastToObject('Heal', 'self')
    UO.Print(STR(accepted))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Heal rende self la destinazione del successivo cursore del server.

### Numerico ID

```vb
# Numerico ID
#
# Posiziona un oggetto bersaglio in attesa e invia un incantesimo per nome o numero ID.
#
# Integer/risultato logico 1 - il client ha accettato la richiesta Cast; 0 - richiesta respinta.
# Il successo dell'incantesimo non è confermato dal server.

SUB Main()
    # La forma numerica passa ID 4 al client; 1 significa inviare una richiesta.

    # La forma numerica passa ID 4 al client; 1 significa inviare una richiesta.
    VAR accepted = UO.CastToObject(4, UO.Self())
    UO.Print(STR(accepted))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La forma numerica passa ID 4 al client; 1 significa inviare una richiesta.

### Controlla l'oggetto selezionato

```vb
# Controlla l'oggetto selezionato
#
# Posiziona un oggetto bersaglio in attesa e invia un incantesimo per nome o numero ID.
#
# Integer/risultato logico 1 - il client ha accettato la richiesta Cast; 0 - richiesta respinta.
# Il successo dell'incantesimo non è confermato dal server.

SUB Main()
    # Il controllo dell'esistenza locale aiuta a evitare l'utilizzo di lasttarget mancante.

    # Il controllo dell'esistenza locale aiuta a evitare l'utilizzo di lasttarget mancante.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        VAR accepted = UO.CastToObject('Greater Heal', target)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il controllo dell'esistenza locale aiuta a evitare l'utilizzo di lasttarget mancante.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastToObject) · [en](API-UO-CastToObject-en) · [uk](API-UO-CastToObject-uk) · [de](API-UO-CastToObject-de) · [fr](API-UO-CastToObject-fr) · [it](API-UO-CastToObject-it) · [es](API-UO-CastToObject-es) · [zh-tw](API-UO-CastToObject-zh-tw) · [ja](API-UO-CastToObject-ja) · [ko](API-UO-CastToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
