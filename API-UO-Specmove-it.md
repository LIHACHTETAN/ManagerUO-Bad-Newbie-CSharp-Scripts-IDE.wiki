# UO.Specmove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Passa la richiesta di un passaggio direttamente a bridge.

## Sintassi esatta

```text
UO.Specmove(direction:Any) -> Unit
UO.Specmove(direction:Any, running:Any) -> Unit
```

## Parametri

- `direction` — Integer; direction e 7 danno 0..7 N,NE,E,SE,S,SW,W,NW.
- `running` — Opzionale Integer Boolean: 0/nessuno - camminata, diverso da zero - corsa.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias chiama bridge.Step(direction & 7, running != 0) e scarta tutto lo stato 0/2/3/4/5/7; il risultato pubblico è Unit. È un passo/una rotazione, non un percorso. L’attesa interna di Step fino a 10000 ms resta, ma lo script non riceve codici di conferma/rifiuto/timeout.
- La filiale non soddisfa le condizioni runtime MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor da UO.Step. bridge/Player.Walk stesso e il server continuano a controllare il movimento.
- QueueStep verifica giocatore, connessione, direzione, coda, ritmo e passabilità locale nel thread del gioco. Ogni chiamata conserva le generazioni Confirm/Deny del proprio sequence e Walker prima di Player.Walk, poi restituisce Result con questa istantanea. Step e StepControlled in attesa confrontano quella coppia, non campi condivisi sovrascritti da un’altra richiesta; sostituire giocatore/Walker termina l’attesa con errore generale. La conferma di un altro comando non conferma questo passo. Una rotazione senza spostamento resta distinta.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

ExecuteLegacyManualAlias chiama bridge.Step(direction & 7, running != 0) e scarta tutto lo stato 0/2/3/4/5/7; il risultato pubblico è Unit. È un passo/una rotazione, non un percorso. L’attesa interna di Step fino a 10000 ms resta, ma lo script non riceve codici di conferma/rifiuto/timeout.

ExecuteLegacyManualAlias chiama bridge.Step(direction&7,running!=0), quindi scarta lo 1/0 restituito. Questo è un passo, non un percorso verso una coordinata.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. Step

QueueStep verifica giocatore, connessione, direzione, coda, ritmo e passabilità locale nel thread del gioco. Ogni chiamata conserva le generazioni Confirm/Deny del proprio sequence e Walker prima di Player.Walk, poi restituisce Result con questa istantanea. Step e StepControlled in attesa confrontano quella coppia, non campi condivisi sovrascritti da un’altra richiesta; sostituire giocatore/Walker termina l’attesa con errore generale. La conferma di un altro comando non conferma questo passo. Una rotazione senza spostamento resta distinta.

```text
0 / 2 / 3 / 4 / 5 / 7
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Step`.

#### 3. QueueStep

QueueStep verifica giocatore, connessione, direzione, coda, ritmo e passabilità locale nel thread del gioco. Ogni chiamata conserva le generazioni Confirm/Deny del proprio sequence e Walker prima di Player.Walk, poi restituisce Result con questa istantanea. Step e StepControlled in attesa confrontano quella coppia, non campi condivisi sovrascritti da un’altra richiesta; sostituire giocatore/Walker termina l’attesa con errore generale. La conferma di un altro comando non conferma questo passo. Una rotazione senza spostamento resta distinta.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `QueueStep`.

La filiale non soddisfa le condizioni runtime MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor da UO.Step. bridge/Player.Walk stesso e il server continuano a controllare il movimento.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Passa la richiesta di un passaggio direttamente a bridge.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Passa la richiesta di un passaggio direttamente a bridge.

    # Passa la richiesta di un passaggio direttamente a bridge.
    UO.Specmove(0)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Passa la richiesta di un passaggio direttamente a bridge.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Passa la richiesta di un passaggio direttamente a bridge.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteLegacyManualAlias chiama bridge.Step(direction&7,running!=0), quindi scarta
    # ha restituito 1/0. Questo è un passo, non un percorso verso una coordinata.

    # ExecuteLegacyManualAlias chiama bridge.Step(direction&7,running!=0), quindi scarta lo 1/0 restituito. Questo è un passo, non un percorso verso una coordinata.
    UO.Specmove(2, 1)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias chiama bridge.Step(direction&7,running!=0), quindi scarta lo 1/0 restituito. Questo è un passo, non un percorso verso una coordinata.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Passa la richiesta di un passaggio direttamente a bridge.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # La filiale non soddisfa le condizioni runtime MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor da
    # UO.Step. bridge/Player.Walk stesso e il server continuano a controllare il movimento.

    # La filiale non soddisfa le condizioni runtime MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor da UO.Step. bridge/Player.Walk stesso e il server continuano a controllare il movimento.
    Dim before = UO.GetX()
    UO.Specmove(2, 0)
    UO.Wait(500)
    UO.Print(UO.GetX() - before)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- La filiale non soddisfa le condizioni runtime MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor da UO.Step. bridge/Player.Walk stesso e il server continuano a controllare il movimento.

## Velocità di movimento normale

Intervallo minimo per passo: a piedi — cammino 400 ms, corsa 200 ms; in sella — cammino 200 ms, corsa 100 ms.

Sono limiti del client, non impostazioni dello shard rilevate automaticamente. Le modalità di velocità del server e il volo sono gestiti separatamente. I timer dello script possono rallentare, ma non ridurre questi limiti.

Passi, percorsi, Follow, mouse/tastiera e mappa condividono la coda del personaggio. Cambiare percorso, girarsi o ricevere una correzione della posizione dal server non annulla la pausa restante dopo una richiesta di passo. Un ritardo non produce raffiche di recupero. Conferme, ostacoli e connessione scadente possono rallentare il movimento.

---

[ru](API-UO-Specmove) · [en](API-UO-Specmove-en) · [uk](API-UO-Specmove-uk) · [de](API-UO-Specmove-de) · [fr](API-UO-Specmove-fr) · [it](API-UO-Specmove-it) · [es](API-UO-Specmove-es) · [zh-tw](API-UO-Specmove-zh-tw) · [ja](API-UO-Specmove-ja) · [ko](API-UO-Specmove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
