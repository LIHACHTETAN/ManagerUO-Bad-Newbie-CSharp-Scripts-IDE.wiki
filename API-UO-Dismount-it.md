# UO.Dismount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede lo smontaggio se il personaggio è attualmente montato.

## Sintassi esatta

```text
UO.Dismount() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito. Chiama come linea separata, non confrontare il risultato con 1/TRUE. Controlla il livello 25 dopo che il server ha risposto.

## Comportamento

- Il comando invia una richiesta per utilizzare l'oggetto protocollo UO (0x06), senza emulazione del mouse. Bypassa il gestore dell'interfaccia comune double-click: in war mode la richiesta non è sostituita da un attacco.
- Lo stato della montatura viene letto dal layer 25. Cambia dopo i dati del server; il rientro dal comando non conferma il completamento dell'atterraggio/discesa.
- Le richieste mount/dismount ripetute vengono temporaneamente unite: finché il livello non cambia, il carattere non cambia o i secondi 5 scadono, non viene inviata una nuova richiesta. Ciò protegge dalla duplicazione tra gli script.
- Se il personaggio è assente, fuori gioco o per un personaggio morto, la richiesta non viene inviata. Le regole finali per proprietà, disponibilità e posti a sedere sono determinate dal server.
- Se il layer 25 è vuoto, non vi è alcuna query e paperdoll non si apre. L'utilità boat item con graphic 0x3E96 non conta come una cavalcatura normale per questa squadra.
- UO.Exec("dismount") chiama lo stesso gestore e utilizza la stessa protezione da riproduzione. Non è possibile passare parametri nella riga dismount: un argomento aggiuntivo causa un errore e non invia la richiesta.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Il ramo Dismount chiama il metodo dedicato bridge.Dismount.

Il comune UseObject/GameActions.DoubleClick non viene utilizzato.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Dismount

Trasferisce una richiesta per uno streaming di gioco allo BasicMountController generale.

Il controller controlla il giocatore, il livello, la destinazione e la richiesta precedente in sospeso.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Dismount`.

#### 3. Request

Per una richiesta valida, ricorda il carattere/livello corrente e l'ora.

Passa serial a Send_DoubleClick: il nome della funzione del pacchetto 0x06. Lo strato stesso non cambia.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicMountController.cs`; функция `Request`.

L'esempio di attesa riportato di seguito è limitato nel tempo e verifica uno stato osservabile; il server potrebbe non funzionare.


## Esempi

### Richiedi lo smontaggio

```vb
# Richiedi lo smontaggio
#
# Richiede lo smontaggio se il personaggio è attualmente montato.
#
# Unit - Non esiste alcun valore restituito. Chiama come linea separata, non confrontare il
# risultato con 1/TRUE. Controlla il livello 25 dopo che il server ha risposto.

SUB Main()
    # Non ci sono parametri. Non esiste nemmeno un valore restituito.

    # Se il layer 25 è vuoto, il comando non invia nulla.
    UO.Dismount()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono parametri. Non esiste nemmeno un valore restituito.

### Verificare la disponibilità dell'elemento di montaggio prima della richiesta

```vb
# Verificare la disponibilità dell'elemento di montaggio prima della richiesta
#
# Richiede lo smontaggio se il personaggio è attualmente montato.
#
# Unit - Non esiste alcun valore restituito. Chiama come linea separata, non confrontare il
# risultato con 1/TRUE. Controlla il livello 25 dopo che il server ha risposto.

SUB Main()
    # ridden - ID dell'elemento del livello, non il target per chiamare nuovamente Mount. Dismount
    # accetta zero argomenti.

    # ridden - ID dell'elemento del livello, non il target per chiamare nuovamente Mount. Dismount accetta zero argomenti.
    VAR ridden = UO.ObjAtLayer(25)
    IF ridden = 0 THEN
        UO.Print("No loaded mount layer")
        RETURN
    END IF
    UO.Print("Mounted item ID: " + CStr(ridden))
    UO.Dismount()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ridden - ID dell'elemento del livello, non il target per chiamare nuovamente Mount. Dismount accetta zero argomenti.

### Completa la funzione di attesa del livello vuoto

```vb
# Completa la funzione di attesa del livello vuoto
#
# Richiede lo smontaggio se il personaggio è attualmente montato.
#
# Unit - Non esiste alcun valore restituito. Chiama come linea separata, non confrontare il
# risultato con 1/TRUE. Controlla il livello 25 dopo che il server ha risposto.

SUB Main()
    # Helper restituisce TRUE se il livello è già vuoto o è diventato vuoto entro le aspettative.
    # Non invia più di una richiesta.
    # Si tratta di un controllo dello stato del client dopo la risposta del server, non del valore
    # restituito di UO.Dismount.

    # Helper restituisce TRUE se il livello è già vuoto o è diventato vuoto entro le aspettative. Non invia più di una richiesta.
    VAR dismounted = TryDismount()
    UO.Print("Mount layer empty: " + CStr(dismounted))
END SUB

FUNCTION TryDismount()
    IF UO.ObjAtLayer(25) = 0 THEN
        RETURN TRUE
    END IF
    UO.Dismount()
    VAR attempts = 0
    WHILE attempts < 20
        IF UO.ObjAtLayer(25) = 0 THEN
            RETURN TRUE
        END IF
        WAIT(50)
        attempts = attempts + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- Helper restituisce TRUE se il livello è già vuoto o è diventato vuoto entro le aspettative. Non invia più di una richiesta.
- Si tratta di un controllo dello stato del client dopo la risposta del server, non del valore restituito di UO.Dismount.

---

[ru](API-UO-Dismount) · [en](API-UO-Dismount-en) · [uk](API-UO-Dismount-uk) · [de](API-UO-Dismount-de) · [fr](API-UO-Dismount-fr) · [it](API-UO-Dismount-it) · [es](API-UO-Dismount-es) · [zh-tw](API-UO-Dismount-zh-tw) · [ja](API-UO-Dismount-ja) · [ko](API-UO-Dismount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
