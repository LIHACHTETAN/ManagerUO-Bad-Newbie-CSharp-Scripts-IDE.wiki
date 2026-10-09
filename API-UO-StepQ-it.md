# UO.StepQ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede un passaggio nella coda; il modulo aggiuntivo potrà attendere che la coda si liberi e venga confermato.

## Sintassi esatta

```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```

## Parametri

- `direction` — Direzione 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. L'implementazione applica un &7; bit a bit. utilizzare 0..7 per chiarezza.
- `run` — TRUE/1 - richiesta di esecuzione, FALSE/0 - passo. I ritardi di movimento del server persistono; Non è un moltiplicatore di velocità.
- `timeout` — Tempo di attesa della coda opzionale in ms. 0/negativo non attende il rilascio; con waitForAck=TRUE e timeout=0 è prevista la conferma prima di 10000 ms. Se il valore è positivo, l'attesa della conferma riceve un periodo separato della stessa durata.
- `queue` — Flag opzionale, predefinito TRUE. FALSE invia forcePacket quando richiede un passo; non sovrascrive le restrizioni del server né cancella la coda accumulata.
- `waitForAck` — FALSE/assenza - restituisce immediatamente il risultato dell'istruzione. TRUE: attende la conferma/rifiuto per il passaggio inviato.

## Restituisce

Integer senza waitForAck: 0..255 - sequence della richiesta inviata, incluso 0 valido; 256 - solo rotazione; -2 - ostacolo sul client; -1 - guasto generale/coda piena/spegnimento/resistenza. Con waitForAck=TRUE: 7 - conferma, 5 - errore del server, 4 - timeout; -1/-2/256 mantengono il significato precedente. Il numero 7 nel modulo senza attesa è sequence, non una conferma. Controllare IF result non è sufficiente.

## Comportamento

- Una squadra può prima ruotare il personaggio; questo non significa necessariamente passare alla casella successiva.
- Vengono presi in considerazione moveCheckStamina, moveExitOnDisconnect e moveOpenDoor. Il divieto del server e il divieto locale sono diversi.
- Non ripetere il comando in loop senza analizzare il risultato e WAIT: la coda di movimento e la velocità del server sono limitate.
- Senza attesa, il comando non conferma il cambio di posizione. LastStepQUsedDoor mostra un tentativo di apertura della porta, non il risultato del passaggio.
- QueueStep verifica giocatore, connessione, direzione, coda, ritmo e passabilità locale nel thread del gioco. Ogni chiamata conserva le generazioni Confirm/Deny del proprio sequence e Walker prima di Player.Walk, poi restituisce Result con questa istantanea. Step e StepControlled in attesa confrontano quella coppia, non campi condivisi sovrascritti da un’altra richiesta; sostituire giocatore/Walker termina l’attesa con errore generale. La conferma di un altro comando non conferma questo passo. Una rotazione senza spostamento resta distinta.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. Register

Richiede un passaggio nella coda; il modulo aggiuntivo potrà attendere che la coda si liberi e venga confermato.

Moduli registrati:
```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```

Una squadra può prima ruotare il personaggio; questo non significa necessariamente passare alla casella successiva.

Frammento testato C#:
```csharp
                string[] names = { "direction", "run", "timeout", "queue", "waitForAck" };
                metadata.Add(new NativeSubrutineDefinition("UO.StepQ", capturedArity,
                    values => new InjectionValue(CompactStepQ(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactStepQ", names, capturedArity,
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Register`.

#### 2. QueueStep

QueueStep verifica giocatore, connessione, direzione, coda, ritmo e passabilità locale nel thread del gioco. Ogni chiamata conserva le generazioni Confirm/Deny del proprio sequence e Walker prima di Player.Walk, poi restituisce Result con questa istantanea. Step e StepControlled in attesa confrontano quella coppia, non campi condivisi sovrascritti da un’altra richiesta; sostituire giocatore/Walker termina l’attesa con errore generale. La conferma di un altro comando non conferma questo passo. Una rotazione senza spostamento resta distinta.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `QueueStep`.

#### 3. StepControlled

QueueStep verifica giocatore, connessione, direzione, coda, ritmo e passabilità locale nel thread del gioco. Ogni chiamata conserva le generazioni Confirm/Deny del proprio sequence e Walker prima di Player.Walk, poi restituisce Result con questa istantanea. Step e StepControlled in attesa confrontano quella coppia, non campi condivisi sovrascritti da un’altra richiesta; sostituire giocatore/Walker termina l’attesa con errore generale. La conferma di un altro comando non conferma questo passo. Una rotazione senza spostamento resta distinta.

```text
sequence: 0..255; turn: 256; error: -1/-2; waitForAck: 7/5/4
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `StepControlled`.

Integer senza waitForAck: 0..255 - sequence della richiesta inviata, incluso 0 valido; 256 - solo rotazione; -2 - ostacolo sul client; -1 - guasto generale/coda piena/spegnimento/resistenza. Con waitForAck=TRUE: 7 - conferma, 5 - errore del server, 4 - timeout; -1/-2/256 mantengono il significato precedente. Il numero 7 nel modulo senza attesa è sequence, non una conferma. Controllare IF result non è sufficiente.


## Esempi

### Ottieni sequence senza aspettare

```vb
# Ottieni sequence senza aspettare
#
# Richiede un passaggio nella coda; il modulo aggiuntivo può attendere che la coda si liberi e
# conferma.
#
# Integer senza waitForAck: 0..255 - sequence della richiesta inviata, incluso 0 valido; 256 —
# girare solo; -2 - ostacolo sul client; -1 - guasto generale/completo
# coda/taglio/resistenza. Con waitForAck=TRUE: 7 - conferma, 5 - errore del server, 4 -
# tempo fuori; -1/-2/256 mantengono il significato precedente. Il numero 7 nel modulo senza attesa è sequence, no
# conferma. Controllare IF result non è sufficiente.

SUB Main()
    # direction=2 - E, run=FALSE. Due argomenti indicano l'impostazione normale senza attendere
    # conferma.
    # sequence=0 è un successo di stadiazione accettabile; sequence=256 significa svolta.

    VAR sequence = UO.StepQ(2, FALSE)
    IF sequence >= 0 AND sequence <= 255 THEN
        UO.Print('Queued sequence: ' + STR(sequence))
    ELSE
        UO.Print('Queue status: ' + STR(sequence))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- direction=2 - E, run=FALSE. Due argomenti indicano l'impostazione normale senza attendere la conferma.
- sequence=0 è un successo di stadiazione accettabile; sequence=256 significa svolta.

### Attendi conferma

```vb
# Attendi conferma
#
# Richiede un passaggio nella coda; il modulo aggiuntivo può attendere che la coda si liberi e
# conferma.
#
# Integer senza waitForAck: 0..255 - sequence della richiesta inviata, incluso 0 valido; 256 —
# girare solo; -2 - ostacolo sul client; -1 - guasto generale/completo
# coda/taglio/resistenza. Con waitForAck=TRUE: 7 - conferma, 5 - errore del server, 4 -
# tempo fuori; -1/-2/256 mantengono il significato precedente. Il numero 7 nel modulo senza attesa è sequence, no
# conferma. Controllare IF result non è sufficiente.

SUB Main()
    # direction=4 - S, run=TRUE, timeout=1500 ms. queue=TRUE, waitForAck=TRUE.
    # L'attesa del posto e la successiva conferma possono richiedere fino a due intervalli di 1500 ms. 256 richiede
    # contabilità separata della rotazione.

    VAR status = UO.StepQ(4, TRUE, 1500, TRUE, TRUE)
    IF status == 7 THEN
        UO.Print('Server confirmed')
    ELSE
        UO.Print('Step status: ' + STR(status))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- direction=4 - S, run=TRUE, timeout=1500 ms. queue=TRUE, waitForAck=TRUE.
- L'attesa del posto e la successiva conferma possono richiedere fino a due intervalli di 1500 ms. 256 richiede una considerazione separata della rotazione.

### Trattare separatamente la parete locale

```vb
# Trattare separatamente la parete locale
#
# Richiede un passaggio nella coda; il modulo aggiuntivo può attendere che la coda si liberi e
# conferma.
#
# Integer senza waitForAck: 0..255 - sequence della richiesta inviata, incluso 0 valido; 256 —
# girare solo; -2 - ostacolo sul client; -1 - guasto generale/completo
# coda/taglio/resistenza. Con waitForAck=TRUE: 7 - conferma, 5 - errore del server, 4 -
# tempo fuori; -1/-2/256 mantengono il significato precedente. Il numero 7 nel modulo senza attesa è sequence, no
# conferma. Controllare IF result non è sufficiente.

SUB Main()
    # direction=6 - W, run=FALSE; timeout=0 non attende in fila; queue=FALSE richiede forcePacket,
    # waitForAck=FALSE.
    # ForcePacket non dà il diritto di attraversare il muro. Per -2, calcola invece un percorso diverso
    # reinvio alla stessa cella.

    VAR status = UO.StepQ(6, FALSE, 0, FALSE, FALSE)
    IF status == -2 THEN
        UO.Print('Local obstacle; calculate another route')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- direction=6 - W, run=FALSE; timeout=0 non attende in fila; queue=FALSE richiede forcePacket, waitForAck=FALSE.
- ForcePacket non dà il diritto di attraversare il muro. Con -2, calcola un percorso diverso invece di inviarlo nuovamente nella stessa piazza.

## Velocità di movimento normale

Intervallo minimo per passo: a piedi — cammino 400 ms, corsa 200 ms; in sella — cammino 200 ms, corsa 100 ms.

Sono limiti del client, non impostazioni dello shard rilevate automaticamente. Le modalità di velocità del server e il volo sono gestiti separatamente. I timer dello script possono rallentare, ma non ridurre questi limiti.

Passi, percorsi, Follow, mouse/tastiera e mappa condividono la coda del personaggio. Cambiare percorso, girarsi o ricevere una correzione della posizione dal server non annulla la pausa restante dopo una richiesta di passo. Un ritardo non produce raffiche di recupero. Conferme, ostacoli e connessione scadente possono rallentare il movimento.

---

[ru](API-UO-StepQ) · [en](API-UO-StepQ-en) · [uk](API-UO-StepQ-uk) · [de](API-UO-StepQ-de) · [fr](API-UO-StepQ-fr) · [it](API-UO-StepQ-it) · [es](API-UO-StepQ-es) · [zh-tw](API-UO-StepQ-zh-tw) · [ja](API-UO-StepQ-ja) · [ko](API-UO-StepQ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
