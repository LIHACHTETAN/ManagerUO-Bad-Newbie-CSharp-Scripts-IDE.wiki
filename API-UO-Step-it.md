# UO.Step

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede un singolo passo/rotazione e, se è stato inviato un passo, attende la conferma del server.

## Sintassi esatta

```text
UO.Step(Direction:Any, Running:Any) -> Any
```

## Parametri

- `Direction` — Direzione 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. L'implementazione applica un &7; bit a bit. utilizzare 0..7 per chiarezza.
- `Running` — TRUE/1 - richiesta di esecuzione, FALSE/0 - passo. I ritardi di movimento del server persistono; Non è un moltiplicatore di velocità.

## Restituisce

Integer: 7 - si conferma il passo oppure si esegue solo un giro; 5 - il server ha rifiutato il passaggio; 4: conferma scaduta (fino a 10000 ms); 3 - passo bloccato dal cliente; 2 - la coda è piena; 0 - guasto generale, arresto o durata insufficiente. Questo non è true/false: ad esempio, un codice diverso da zero 5 significa guasto.

## Comportamento

- Una squadra può prima ruotare il personaggio; questo non significa necessariamente passare alla casella successiva.
- Vengono presi in considerazione moveCheckStamina, moveExitOnDisconnect e moveOpenDoor. Il divieto del server e il divieto locale sono diversi.
- Non ripetere il comando in loop senza analizzare il risultato e WAIT: la coda di movimento e la velocità del server sono limitate.
- QueueStep verifica giocatore, connessione, direzione, coda, ritmo e passabilità locale nel thread del gioco. Ogni chiamata conserva le generazioni Confirm/Deny del proprio sequence e Walker prima di Player.Walk, poi restituisce Result con questa istantanea. Step e StepControlled in attesa confrontano quella coppia, non campi condivisi sovrascritti da un’altra richiesta; sostituire giocatore/Walker termina l’attesa con errore generale. La conferma di un altro comando non conferma questo passo. Una rotazione senza spostamento resta distinta.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Richiede un singolo passo/rotazione e, se è stato inviato un passo, attende la conferma del server.

Moduli registrati:
```text
UO.Step(Direction:Any, Running:Any) -> Any
```

Una squadra può prima ruotare il personaggio; questo non significa necessariamente passare alla casella successiva.

Frammento testato C#:
```csharp
case "step":
                    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
                        return new InjectionValue(0);
                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
                        return new InjectionValue(0);
                    if (state.MoveOpenDoor != 0)
                        bridge.OpenDoor();
                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. IsOnline

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Vengono presi in considerazione moveCheckStamina, moveExitOnDisconnect e moveOpenDoor. Il divieto del server e il divieto locale sono diversi.

Frammento testato C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsOnline`.

#### 3. OpenDoor

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Non ripetere il comando in loop senza analizzare il risultato e WAIT: la coda di movimento e la velocità del server sono limitate.

Frammento testato C#:
```csharp
public void OpenDoor() => Invoke(GameActions.OpenDoor);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `OpenDoor`.

#### 4. Step

QueueStep verifica giocatore, connessione, direzione, coda, ritmo e passabilità locale nel thread del gioco. Ogni chiamata conserva le generazioni Confirm/Deny del proprio sequence e Walker prima di Player.Walk, poi restituisce Result con questa istantanea. Step e StepControlled in attesa confrontano quella coppia, non campi condivisi sovrascritti da un’altra richiesta; sostituire giocatore/Walker termina l’attesa con errore generale. La conferma di un altro comando non conferma questo passo. Una rotazione senza spostamento resta distinta.

```text
0 / 2 / 3 / 4 / 5 / 7
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Step`.

#### 5. QueueStep

QueueStep verifica giocatore, connessione, direzione, coda, ritmo e passabilità locale nel thread del gioco. Ogni chiamata conserva le generazioni Confirm/Deny del proprio sequence e Walker prima di Player.Walk, poi restituisce Result con questa istantanea. Step e StepControlled in attesa confrontano quella coppia, non campi condivisi sovrascritti da un’altra richiesta; sostituire giocatore/Walker termina l’attesa con errore generale. La conferma di un altro comando non conferma questo passo. Una rotazione senza spostamento resta distinta.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `QueueStep`.

Integer: 7 - si conferma il passo oppure si esegue solo un giro; 5 - il server ha rifiutato il passaggio; 4: conferma scaduta (fino a 10000 ms); 3 - passo bloccato dal cliente; 2 - la coda è piena; 0 - guasto generale, arresto o durata insufficiente. Questo non è true/false: ad esempio, un codice diverso da zero 5 significa guasto.


## Esempi

### Fai un passo verso est

```vb
# Fai un passo verso est
#
# Richiede un singolo passo/rotazione e, se è stato inviato un passo, attende la conferma del server.
#
# Integer: 7 - si conferma il passo oppure si esegue solo un giro; 5 - il server ha rifiutato il passaggio; 4 —
# conferma scaduta (fino a 10000 ms); 3 - passo bloccato dal cliente; 2 - coda
# sovraffollato; 0 - guasto generale, arresto o durata insufficiente. Questo non è true/false:
# ad esempio, un codice diverso da zero 5 significa errore.

SUB Main()
    # Direction=2 - E, Running=FALSE - passo.
    # Viene controllato il codice esatto 7; Per confermare il movimento, confrontare X/Y prima e dopo.

    VAR result = UO.Step(2, FALSE)
    IF result == 7 THEN
        UO.Print('Step accepted or turn completed')
    ELSE
        UO.Print('Movement status: ' + STR(result))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Direction=2 - E, Running=FALSE - passo.
- Viene controllato il codice esatto 7; Per confermare il movimento, confrontare X/Y prima e dopo.

### Distinguere la rotazione dalla traslazione

```vb
# Distinguere la rotazione dalla traslazione
#
# Richiede un singolo passo/rotazione e, se è stato inviato un passo, attende la conferma del server.
#
# Integer: 7 - si conferma il passo oppure si esegue solo un giro; 5 - il server ha rifiutato il passaggio; 4 —
# conferma scaduta (fino a 10000 ms); 3 - passo bloccato dal cliente; 2 - coda
# sovraffollato; 0 - guasto generale, arresto o durata insufficiente. Questo non è true/false:
# ad esempio, un codice diverso da zero 5 significa errore.

SUB Main()
    # Direction=0 - N. Le coordinate vengono lette prima e dopo la chiamata.
    # Una posizione costante è possibile durante la svolta o la caduta, quindi result è necessario separatamente.

    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR result = UO.Step(0, FALSE)
    IF UO.GetX() == x AND UO.GetY() == y THEN
        UO.Print('Position unchanged; status=' + STR(result))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Direction=0 - N. Le coordinate vengono lette prima e dopo la chiamata.
- Una posizione costante è possibile durante la svolta o la caduta, quindi result è necessario separatamente.

### Gestire gli errori del server durante l'esecuzione

```vb
# Gestire gli errori del server durante l'esecuzione
#
# Richiede un singolo passo/rotazione e, se è stato inviato un passo, attende la conferma del server.
#
# Integer: 7 - si conferma il passo oppure si esegue solo un giro; 5 - il server ha rifiutato il passaggio; 4 —
# conferma scaduta (fino a 10000 ms); 3 - passo bloccato dal cliente; 2 - coda
# sovraffollato; 0 - guasto generale, arresto o durata insufficiente. Questo non è true/false:
# ad esempio, un codice diverso da zero 5 significa errore.

SUB Main()
    # Direction=4 — S, Running=TRUE.
    # Codice 5: errore del server. WAIT=250 ms specifica una pausa nello script e non garantisce quella successiva
    # il tentativo avrà successo.

    VAR result = UO.Step(4, TRUE)
    IF result == 5 THEN
        UO.Print('Server denied the step')
        WAIT(250)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Direction=4 — S, Running=TRUE.
- Codice 5: errore del server. WAIT=250 ms mette in pausa lo script e non garantisce che il tentativo successivo avrà successo.

## Velocità di movimento normale

Intervallo minimo per passo: a piedi — cammino 400 ms, corsa 200 ms; in sella — cammino 200 ms, corsa 100 ms.

Sono limiti del client, non impostazioni dello shard rilevate automaticamente. Le modalità di velocità del server e il volo sono gestiti separatamente. I timer dello script possono rallentare, ma non ridurre questi limiti.

Passi, percorsi, Follow, mouse/tastiera e mappa condividono la coda del personaggio. Cambiare percorso, girarsi o ricevere una correzione della posizione dal server non annulla la pausa restante dopo una richiesta di passo. Un ritardo non produce raffiche di recupero. Conferme, ostacoli e connessione scadente possono rallentare il movimento.

---

[ru](API-UO-Step) · [en](API-UO-Step-en) · [uk](API-UO-Step-uk) · [de](API-UO-Step-de) · [fr](API-UO-Step-fr) · [it](API-UO-Step-it) · [es](API-UO-Step-es) · [zh-tw](API-UO-Step-zh-tw) · [ja](API-UO-Step-ja) · [ko](API-UO-Step-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
