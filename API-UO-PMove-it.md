# UO.PMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Comando di spostamento compatibile su X/Y tramite passaggi chiave separati con un limite di 30 secondi.

## Sintassi esatta

```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

## Parametri

- `targetX` — Obiettivo del mondo X.
- `x` — Obiettivo del mondo X.
- `targetY` — Obiettivo del mondo Y.
- `y` — Obiettivo del mondo Y.
- `z` — Il terzo argomento compatibile viene accettato ma ignorato. Per il controllo dell'altezza utilizzare MoveXYZ.

## Restituisce

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non il numero di passi.

## Comportamento

- Si tratta di un semplice movimento verso il bersaglio con una pausa di 75 ms tra i tentativi, senza una ricerca completa di una deviazione. Per nuovi scenari con ostacoli, utilizzare NewMoveXY.
- Se il valore X/Y esatto non viene raggiunto entro 30 secondi, viene visualizzato un messaggio. Il successo non può essere derivato dal risultato Unit; confrontare le coordinate
- MoveOff disabilita i passaggi chiave di questo comando, MoveOn lo abilita di nuovo. PMove con il movimento disattivato può ancora attendere fino al limite.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. PMove

Comando di spostamento compatibile su X/Y tramite passaggi chiave separati con un limite di 30 secondi.

Moduli registrati:
```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

Questo è un semplice movimento verso il bersaglio con una pausa di 75 ms tra i tentativi, senza una ricerca completa di una deviazione. Per nuovi scenari con ostacoli, utilizzare NewMoveXY.

Frammento testato C#:
```csharp
public void PMove(int x, int y, int z) => PMove(x, y);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `PMove`.

#### 2. PMove

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Se il valore X/Y esatto non viene raggiunto entro 30 secondi, viene visualizzato un messaggio. Il successo non può essere derivato dal risultato Unit; confrontare le coordinate

Frammento testato C#:
```csharp
public void PMove(int targetX, int targetY)
        {
            var currentX = GetX();
            var currentY = GetY();
            var timeout = timeSource.Now.AddSeconds(30);

            while ((targetX != currentX || targetY != currentY) && timeSource.Now < timeout)
            {
                var direction = GetDirection(currentX, currentY, targetX, targetY);
                var key = GetKey(direction);

                bridge.MakeStepByKey(key);
                bridge.Wait(75);

                currentX = GetX();
                currentY = GetY();
            }

            if (targetX != currentX || targetY != currentY)
                SystemMessage("PMove stopped: destination was not reached in 30 seconds.");
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `PMove`.

#### 3. MakeStepByKey

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

MoveOff disabilita i passaggi chiave di questo comando, MoveOn lo abilita di nuovo. PMove con il movimento disattivato può ancora attendere fino al limite.

Frammento testato C#:
```csharp
public void MakeStepByKey(int key)
        {
            if (!State.MoveEnabled)
            {
                return;
            }

            Direction? direction = key switch
            {
                33 => (Direction)0,
                39 => (Direction)1,
                34 => (Direction)2,
                40 => (Direction)3,
                35 => (Direction)4,
                37 => (Direction)5,
                36 => (Direction)6,
                38 => (Direction)7,
                >= 0 and <= 7 => (Direction)key,
                _ => null
            };
            if (direction.HasValue)
            {
                Invoke(() =>
                {
                    _manager.StopFollowing();
                    _world.Player?.Walk(direction.Value, false);
                });
            }
        }
        private const int STEP_QUEUE_GENERAL_ERROR = -1;
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `MakeStepByKey`.

#### 4. Wait

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

MoveOff disabilita i passaggi chiave di questo comando, MoveOn lo abilita di nuovo. PMove con il movimento disattivato può ancora attendere fino al limite.

Frammento testato C#:
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Wait`.

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non il numero di passi.


## Esempi

### Passate la piazza successiva

```vb
# Passate la piazza successiva
#
# Comando di spostamento compatibile su X/Y tramite passaggi chiave separati con un limite di 30 secondi.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non è un numero
# passi.

SUB Main()
    # x/y imposta la destinazione. MoveOn abilita i passaggi da tastiera.
    # PMove non restituisce un numero: la posizione viene letta separatamente.

    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    UO.MoveOn()
    UO.PMove(x, y)
    UO.Print('X=' + STR(UO.GetX()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- x/y imposta la destinazione. MoveOn abilita i passaggi da tastiera.
- PMove non restituisce un numero: la posizione viene letta separatamente.

### Controlla il risultato in base alle coordinate

```vb
# Controlla il risultato in base alle coordinate
#
# Comando di spostamento compatibile su X/Y tramite passaggi chiave separati con un limite di 30 secondi.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non è un numero
# passi.

SUB Main()
    # Sostituisci 1445/1690 con il tuo punto accessibile.
    # Il controllo confronta entrambe le coordinate; Unit non è adatto a IF UO.PMove(...).

    VAR x = 1445
    VAR y = 1690
    UO.PMove(x, y)
    IF UO.GetX() == x AND UO.GetY() == y THEN
        UO.Print('Exact XY reached')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Sostituisci 1445/1690 con il tuo punto accessibile.
- Il controllo confronta entrambe le coordinate; Unit non è adatto a IF UO.PMove(...).

### Forma compatibile con il terzo argomento

```vb
# Forma compatibile con il terzo argomento
#
# Comando di spostamento compatibile su X/Y tramite passaggi chiave separati con un limite di 30 secondi.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non è un numero
# passi.

SUB Main()
    # X/Y coincidono con quelli attuali, quindi non è necessario andarci.
    # z=20 viene ignorato e non sale al piano più alto. Per questo è necessario MoveXYZ con un punto reale
    # scale.

    UO.PMove(UO.GetX(), UO.GetY(), 20)
    UO.Print('Actual Z=' + STR(UO.GetZ()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- X/Y coincidono con quelli attuali, quindi non è necessario andarci.
- z=20 viene ignorato e non sale al piano più alto. Per questo è necessario MoveXYZ con un vero punto scala.

## Velocità di movimento normale

Intervallo minimo per passo: a piedi — cammino 400 ms, corsa 200 ms; in sella — cammino 200 ms, corsa 100 ms.

Sono limiti del client, non impostazioni dello shard rilevate automaticamente. Le modalità di velocità del server e il volo sono gestiti separatamente. I timer dello script possono rallentare, ma non ridurre questi limiti.

Passi, percorsi, Follow, mouse/tastiera e mappa condividono la coda del personaggio. Cambiare percorso, girarsi o ricevere una correzione della posizione dal server non annulla la pausa restante dopo una richiesta di passo. Un ritardo non produce raffiche di recupero. Conferme, ostacoli e connessione scadente possono rallentare il movimento.

---

[ru](API-UO-PMove) · [en](API-UO-PMove-en) · [uk](API-UO-PMove-uk) · [de](API-UO-PMove-de) · [fr](API-UO-PMove-fr) · [it](API-UO-PMove-it) · [es](API-UO-PMove-es) · [zh-tw](API-UO-PMove-zh-tw) · [ja](API-UO-PMove-ja) · [ko](API-UO-PMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
