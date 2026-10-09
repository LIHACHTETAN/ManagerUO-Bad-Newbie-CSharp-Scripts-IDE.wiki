# UO.SetWalkUnmountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Modalità: cammino a piedi. Imposta l’intervallo per rallentare o ripristinare la velocità standard. Non consente di superare il ritmo standard.

## Sintassi esatta

```text
UO.SetWalkUnmountTimer(Value:Any) -> Unit
```

## Parametri

- `Value` — Intero obbligatorio in millisecondi, 400..2000. I valori inferiori, incluso zero o un numero negativo, diventano 400; quelli superiori a 2000 diventano 2000.

## Restituisce

Unit: nessun valore. Usare un’istruzione separata. UO.GetWalkUnmountTimer() legge il valore applicato. L’impostazione non conferma un passo.

## Comportamento

- Cambia solo questa modalità; le altre tre hanno timer separati. La chiamata non muove il personaggio, non lo fa salire in sella e non seleziona cammino o corsa.
- L’impostazione è condivisa fra movimento manuale, percorsi della mappa e script del client. Salvare e ripristinare una modifica temporanea; evitare modifiche concorrenti da più procedure.
- Anche la modalità di velocità del server e il volo influenzano la modalità di movimento. Ostacoli, rotazioni, conferme e ritardi di rete possono aumentare il tempo. I fotogrammi saltati non causano raffiche accelerate di recupero.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

Modalità: cammino a piedi. Imposta l’intervallo per rallentare o ripristinare la velocità standard. Non consente di superare il ritmo standard.

#### 1. ExecuteClientApiCompatibility

Value → ClampMoveTimer

Converte Value in Integer e lo limita. SetMovementTimers invia i quattro intervalli al thread del gioco. ConfigureYokoMovementTimers ricontrolla i limiti.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. SetMovementTimers

RunMount, RunUnmount, WalkMount, WalkUnmount

Converte Value in Integer e lo limita. SetMovementTimers invia i quattro intervalli al thread del gioco. ConfigureYokoMovementTimers ricontrolla i limiti.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetMovementTimers`.

#### 3. ConfigureYokoMovementTimers

100 / 200 / 200 / 400 .. 2000 ms

Converte Value in Integer e lo limita. SetMovementTimers invia i quattro intervalli al thread del gioco. ConfigureYokoMovementTimers ricontrolla i limiti.

Sorgente del progetto: `src/ClassicUO.Client/Game/Data/MovementSpeed.cs`; funzione `ConfigureYokoMovementTimers`.

#### 4. Walk

LastStepRequestTime

PlayerMobile.Walk controlla intervallo, limite della coda e prossimo istante consentito. Aumentare gli FPS non accorcia l’intervallo. La sola impostazione non invia pacchetti di movimento.

Sorgente del progetto: `src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs`; funzione `Walk`.

PlayerMobile.Walk controlla intervallo, limite della coda e prossimo istante consentito. Aumentare gli FPS non accorcia l’intervallo. La sola impostazione non invia pacchetti di movimento.


## Esempi

### Ripristinare la velocità standard

```vb
# Ripristinare la velocità standard
#
# Modalità: cammino a piedi. Imposta l’intervallo per rallentare o ripristinare la velocità
# standard. Non consente di superare il ritmo standard.
#
# Unit: nessun valore. Usare un’istruzione separata. UO.GetWalkUnmountTimer() legge il valore
# applicato. L’impostazione non conferma un passo.

SUB Main()
    # Value=400 ms ripristina questa modalità senza avviare percorsi o modificare le altre.

    # Value=400 ms ripristina questa modalità senza avviare percorsi o modificare le altre.
    UO.SetWalkUnmountTimer(400)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Value=400 ms ripristina questa modalità senza avviare percorsi o modificare le altre.

### Rallentare temporaneamente una richiesta

```vb
# Rallentare temporaneamente una richiesta
#
# Modalità: cammino a piedi. Imposta l’intervallo per rallentare o ripristinare la velocità
# standard. Non consente di superare il ritmo standard.
#
# Unit: nessun valore. Usare un’istruzione separata. UO.GetWalkUnmountTimer() legge il valore
# applicato. L’impostazione non conferma un passo.

SUB Main()
    # Value=500 aggiunge 100 ms. Direction=2 significa est; Running=FALSE. Scegliere una direzione
    # libera; per la modalità in sella occorre essere già montati. Step restituisce 7 per una
    # richiesta confermata o una semplice rotazione: non è Boolean né prova di un cambio di casella.
    # FINALLY ripristina l’intervallo dopo il completamento normale o la gestione di un errore.

    # Rallentare temporaneamente una richiesta
    VAR previous = UO.GetWalkUnmountTimer()
    TRY
        UO.SetWalkUnmountTimer(500)
        # Direction=2, Running=FALSE; 7: confirmed / turn only.
        VAR result = UO.Step(2, FALSE)
        IF result <> 7 THEN
            UO.Print(CStr(result))
        END IF
    FINALLY
        UO.SetWalkUnmountTimer(previous)
    END TRY
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Value=500 aggiunge 100 ms. Direction=2 significa est; Running=FALSE. Scegliere una direzione libera; per la modalità in sella occorre essere già montati. Step restituisce 7 per una richiesta confermata o una semplice rotazione: non è Boolean né prova di un cambio di casella. FINALLY ripristina l’intervallo dopo il completamento normale o la gestione di un errore.

### Verificare il limite minimo

```vb
# Verificare il limite minimo
#
# Modalità: cammino a piedi. Imposta l’intervallo per rallentare o ripristinare la velocità
# standard. Non consente di superare il ritmo standard.
#
# Unit: nessun valore. Usare un’istruzione separata. UO.GetWalkUnmountTimer() legge il valore
# applicato. L’impostazione non conferma un passo.

SUB Main()
    # Value=1 viene limitato a 400. L’esempio non invia richieste di movimento e ripristina il
    # valore originale.

    # Verificare il limite minimo
    VAR previous = UO.GetWalkUnmountTimer()
    TRY
        UO.SetWalkUnmountTimer(1)
        VAR applied = UO.GetWalkUnmountTimer()
        UO.Print(CStr(applied))
    FINALLY
        UO.SetWalkUnmountTimer(previous)
    END TRY
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Value=1 viene limitato a 400. L’esempio non invia richieste di movimento e ripristina il valore originale.

---

[ru](API-UO-SetWalkUnmountTimer) · [en](API-UO-SetWalkUnmountTimer-en) · [uk](API-UO-SetWalkUnmountTimer-uk) · [de](API-UO-SetWalkUnmountTimer-de) · [fr](API-UO-SetWalkUnmountTimer-fr) · [it](API-UO-SetWalkUnmountTimer-it) · [es](API-UO-SetWalkUnmountTimer-es) · [zh-tw](API-UO-SetWalkUnmountTimer-zh-tw) · [ja](API-UO-SetWalkUnmountTimer-ja) · [ko](API-UO-SetWalkUnmountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
