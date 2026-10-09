# UO.SetRunMountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Modalità: corsa in sella. Imposta l’intervallo per rallentare o ripristinare la velocità standard. Non consente di superare il ritmo standard.

## Sintassi esatta

```text
UO.SetRunMountTimer(Value:Any) -> Unit
```

## Parametri

- `Value` — Intero obbligatorio in millisecondi, 100..2000. I valori inferiori, incluso zero o un numero negativo, diventano 100; quelli superiori a 2000 diventano 2000.

## Restituisce

Unit: nessun valore. Usare un’istruzione separata. UO.GetRunMountTimer() legge il valore applicato. L’impostazione non conferma un passo.

## Comportamento

- Cambia solo questa modalità; le altre tre hanno timer separati. La chiamata non muove il personaggio, non lo fa salire in sella e non seleziona cammino o corsa.
- L’impostazione è condivisa fra movimento manuale, percorsi della mappa e script del client. Salvare e ripristinare una modifica temporanea; evitare modifiche concorrenti da più procedure.
- Anche la modalità di velocità del server e il volo influenzano la modalità di movimento. Ostacoli, rotazioni, conferme e ritardi di rete possono aumentare il tempo. I fotogrammi saltati non causano raffiche accelerate di recupero.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

Modalità: corsa in sella. Imposta l’intervallo per rallentare o ripristinare la velocità standard. Non consente di superare il ritmo standard.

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
# Modalità: corsa in sella. Imposta l’intervallo per rallentare o ripristinare la velocità
# standard. Non consente di superare il ritmo standard.
#
# Unit: nessun valore. Usare un’istruzione separata. UO.GetRunMountTimer() legge il valore
# applicato. L’impostazione non conferma un passo.

SUB Main()
    # Value=100 ms ripristina questa modalità senza avviare percorsi o modificare le altre.

    # Value=100 ms ripristina questa modalità senza avviare percorsi o modificare le altre.
    UO.SetRunMountTimer(100)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Value=100 ms ripristina questa modalità senza avviare percorsi o modificare le altre.

### Rallentare temporaneamente una richiesta

```vb
# Rallentare temporaneamente una richiesta
#
# Modalità: corsa in sella. Imposta l’intervallo per rallentare o ripristinare la velocità
# standard. Non consente di superare il ritmo standard.
#
# Unit: nessun valore. Usare un’istruzione separata. UO.GetRunMountTimer() legge il valore
# applicato. L’impostazione non conferma un passo.

SUB Main()
    # Value=200 aggiunge 100 ms. Direction=2 significa est; Running=TRUE. Scegliere una direzione
    # libera; per la modalità in sella occorre essere già montati. Step restituisce 7 per una
    # richiesta confermata o una semplice rotazione: non è Boolean né prova di un cambio di casella.
    # FINALLY ripristina l’intervallo dopo il completamento normale o la gestione di un errore.

    # Rallentare temporaneamente una richiesta
    VAR previous = UO.GetRunMountTimer()
    TRY
        UO.SetRunMountTimer(200)
        # Direction=2, Running=TRUE; 7: confirmed / turn only.
        VAR result = UO.Step(2, TRUE)
        IF result <> 7 THEN
            UO.Print(CStr(result))
        END IF
    FINALLY
        UO.SetRunMountTimer(previous)
    END TRY
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Value=200 aggiunge 100 ms. Direction=2 significa est; Running=TRUE. Scegliere una direzione libera; per la modalità in sella occorre essere già montati. Step restituisce 7 per una richiesta confermata o una semplice rotazione: non è Boolean né prova di un cambio di casella. FINALLY ripristina l’intervallo dopo il completamento normale o la gestione di un errore.

### Verificare il limite minimo

```vb
# Verificare il limite minimo
#
# Modalità: corsa in sella. Imposta l’intervallo per rallentare o ripristinare la velocità
# standard. Non consente di superare il ritmo standard.
#
# Unit: nessun valore. Usare un’istruzione separata. UO.GetRunMountTimer() legge il valore
# applicato. L’impostazione non conferma un passo.

SUB Main()
    # Value=1 viene limitato a 100. L’esempio non invia richieste di movimento e ripristina il
    # valore originale.

    # Verificare il limite minimo
    VAR previous = UO.GetRunMountTimer()
    TRY
        UO.SetRunMountTimer(1)
        VAR applied = UO.GetRunMountTimer()
        UO.Print(CStr(applied))
    FINALLY
        UO.SetRunMountTimer(previous)
    END TRY
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Value=1 viene limitato a 100. L’esempio non invia richieste di movimento e ripristina il valore originale.

---

[ru](API-UO-SetRunMountTimer) · [en](API-UO-SetRunMountTimer-en) · [uk](API-UO-SetRunMountTimer-uk) · [de](API-UO-SetRunMountTimer-de) · [fr](API-UO-SetRunMountTimer-fr) · [it](API-UO-SetRunMountTimer-it) · [es](API-UO-SetRunMountTimer-es) · [zh-tw](API-UO-SetRunMountTimer-zh-tw) · [ja](API-UO-SetRunMountTimer-ja) · [ko](API-UO-SetRunMountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
