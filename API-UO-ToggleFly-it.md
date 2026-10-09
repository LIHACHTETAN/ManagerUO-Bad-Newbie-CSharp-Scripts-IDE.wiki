# UO.ToggleFly

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede di cambiare volo del proprio Gargoyle: da terra a volo, da volo a terra. Questa è un'azione e UO.Flying() controlla solo lo stato. Il comando sarà utile prima di un percorso che richiede una determinata modalità.

## Sintassi esatta

```text
UO.ToggleFly() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Questa non è TRUE/FALSE o una conferma del server. Controllare il risultato effettivo utilizzando UO.Flying() dopo aver elaborato la risposta del server.

## Comportamento

- L'unica forma è UO.ToggleFly(), senza ID, coordinate e parametro TRUE/FALSE. Si riferisce al tuo personaggio; il volo di un altro mobile non può essere modificato.
- Invia la richiesta 0xBF con il sottocomando 0x0032. La chiamata in sé non controlla la razza, la versione del protocollo, le autorizzazioni del server o la modalità corrente; sceglilo per il tuo Gargoyle su un server con supporto di volo.
- Il server potrebbe non funzionare e l'aggiornamento dello stato arriverà successivamente. Non chiamare ToggleFly in un ciclo di attesa: richiamare nuovamente potrebbe annullare lo scambio precedente. Invia una richiesta e leggi Flying fino al timeout.
- L'altezza di Z e il segno di volo sono dati diversi. UO.Flying() restituisce Integer 1/TRUE o 0/FALSE; FALSE è possibile anche se non è presente alcun carattere o il vecchio protocollo.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Il ramo togglefly chiama bridge.ToggleFly.

Restituisce Unit immediatamente senza attendere la conferma della modalità.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ToggleFly

Tramite Invoke invia lo streaming del gioco.

Non assegna localmente il nuovo flag Flying.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ToggleFly`.

#### 3. Send_ToggleGargoyleFlying

Genera il pacchetto 0xBF / 0x0032.

L'accettazione e il nuovo stato sono determinati dal server; API non restituisce un riconoscimento.

Исходник проекта: `src/ClassicUO.Client/Network/OutgoingPackets.cs`; функция `Send_ToggleGargoyleFlying`.

EnsureFlight di seguito è riportata la funzione completa BASIC: controlla la modalità iniziale, invia un comando e attende lo stato per un tempo limitato.


## Esempi

### Abilita il volo se necessario e controlla il risultato

```vb
SUB Main()
    # timeoutMs = 2000; poll interval = 50 ms; at most one toggle request.
    IF EnsureFlight(2000) THEN
        UO.Print("Flight confirmed; ready for the next stage")
    ELSE
        UO.Print("Flight not confirmed; route was not started")
    END IF
END SUB

FUNCTION EnsureFlight(timeoutMs)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    IF UO.Flying() THEN
        RETURN TRUE
    END IF
    UO.ToggleFly()
    VAR waited = 0
    WHILE waited < timeoutMs
        IF NOT UO.Connected() THEN
            RETURN FALSE
        END IF
        IF UO.Flying() THEN
            RETURN TRUE
        END IF
        WAIT(50)
        waited += 50
    WEND
    RETURN UO.Flying()
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'esempio è destinato al suo Gargoyle su un server di supporto al volo. EnsureFlight(timeoutMs) restituisce 1/TRUE se viene osservato il volo, altrimenti 0/FALSE. 2000: limite di attesa in millisecondi; controlla ogni 50 ms. Se stai già volando, ToggleFly non verrà chiamato. Viene inviata al massimo una richiesta, poi viene controllato lo stato della risposta. La pausa dello script/il ritardo della pianificazione può aumentare il tempo reale.

### Richiedi l'imbarco solo durante il volo

```vb
SUB Main()
    # Non cambiamo la modalità se il volo è già spento o manca il personaggio.
    IF UO.Connected() AndAlso UO.Flying() THEN
        UO.ToggleFly()
        VAR checks = 0
        WHILE UO.Connected() AndAlso UO.Flying() AndAlso checks < 40
            WAIT(50)
            checks += 1
        WEND
        IF UO.Connected() AndAlso NOT UO.Flying() THEN
            UO.Print("Landing state observed")
        ELSE
            UO.Print("Landing not confirmed")
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Fino a quando 40 attende 50 ms, solo una richiesta. Il controllo Connected impedisce che l'arresto venga accettato come atterraggio riuscito. Mettere in pausa lo script può aumentare il tempo effettivo.

### Comando di commutazione manuale per tasto di scelta rapida

```vb
SUB Main()
    # Conscio toggle: lo stato cambia nella direzione opposta.
    IF UO.Connected() AndAlso NOT UO.Dead() THEN
        UO.ToggleFly()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Assegnare Main a un tasto per una richiesta di commutazione. Questo non è EnsureFlight: premere nuovamente durante l'atterraggio delle richieste di volo. Una ripetizione chiave o due script paralleli possono inviare più richieste; nessun limitatore è installato qui.

---

[ru](API-UO-ToggleFly) · [en](API-UO-ToggleFly-en) · [uk](API-UO-ToggleFly-uk) · [de](API-UO-ToggleFly-de) · [fr](API-UO-ToggleFly-fr) · [it](API-UO-ToggleFly-it) · [es](API-UO-ToggleFly-es) · [zh-tw](API-UO-ToggleFly-zh-tw) · [ja](API-UO-ToggleFly-ja) · [ko](API-UO-ToggleFly-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
