# UO.Mount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richieste di montare la montatura/oggetto selezionato.

## Sintassi esatta

```text
UO.Mount() -> Unit
UO.Mount(mount:Any) -> Unit
```

## Parametri

- `mount` — Bersagli serial opzionali. Senza argomenti, viene preso LastTarget. Questo è ID, non graphic/type. Uno mobile attivo deve essere caricato e posizionato a non più di una cella; l'oggetto deve essere nell'inventario del personaggio (ad esempio, ethereal mount). Un oggetto arbitrario nell'inventario non diventa montabile: lo decide il server.

## Restituisce

Unit - Non esiste alcun valore restituito. Chiama come linea separata, non confrontare il risultato con 1/TRUE. Controlla il livello 25 dopo che il server ha risposto.

## Comportamento

- Il comando invia una richiesta per utilizzare l'oggetto protocollo UO (0x06), senza emulazione del mouse. Bypassa il gestore dell'interfaccia comune double-click: in war mode la richiesta non è sostituita da un attacco.
- Lo stato della montatura viene letto dal layer 25. Cambia dopo i dati del server; il rientro dal comando non conferma il completamento dell'atterraggio/discesa.
- Le richieste mount/dismount ripetute vengono temporaneamente unite: finché il livello non cambia, il carattere non cambia o i secondi 5 scadono, non viene inviata una nuova richiesta. Ciò protegge dalla duplicazione tra gli script.
- Se il personaggio è assente, fuori gioco o per un personaggio morto, la richiesta non viene inviata. Le regole finali per proprietà, disponibilità e posti a sedere sono determinate dal server.
- Se il personaggio è già montato, il bersaglio è 0/self, distrutto, morto o non disponibile nelle condizioni specificate, la richiesta non viene inviata. L'oggetto a terra viene respinto.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Il ramo Mount chiama il metodo dedicato bridge.Mount.

Il comune UseObject/GameActions.DoubleClick non viene utilizzato.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Mount

Trasferisce una richiesta per uno streaming di gioco allo BasicMountController generale.

Il controller controlla il giocatore, il livello, la destinazione e la richiesta precedente in sospeso.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Mount`.

#### 3. Request

Per una richiesta valida, ricorda il carattere/livello corrente e l'ora.

Passa serial a Send_DoubleClick: il nome della funzione del pacchetto 0x06. Lo strato stesso non cambia.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicMountController.cs`; функция `Request`.

L'esempio di attesa riportato di seguito è limitato nel tempo e verifica uno stato osservabile; il server potrebbe non funzionare.


## Esempi

### Atterraggio su lasttarget senza parametri

```vb
# Atterraggio su lasttarget senza parametri
#
# Richieste di montare la montatura/oggetto selezionato.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata, non confrontare il risultato con
# 1/TRUE. Controlla il livello 25 dopo che il server ha risposto.

SUB Main()
    # Nessun argomento: viene utilizzato LastTarget. Print non conferma il consenso del server.

    # Per prima cosa, seleziona la tua cavalcatura come gioco target.
    IF lasttarget = 0 THEN
        UO.Print("Mount target not selected")
        RETURN
    END IF
    UO.Mount()
    UO.Print("Mount request processed locally")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Nessun argomento: viene utilizzato LastTarget. Print non conferma il consenso del server.

### Passa ID esplicito e controlla il livello

```vb
# Passa ID esplicito e controlla il livello
#
# Richieste di montare la montatura/oggetto selezionato.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata, non confrontare il risultato con
# 1/TRUE. Controlla il livello 25 dopo che il server ha risposto.

SUB Main()
    # mount=target, il numero 25 si riferisce al proprio livello di carattere. Se già in sella, nuova richiesta
    # non richiesto.

    VAR target = lasttarget
    IF target = 0 THEN
        RETURN
    END IF
    IF UO.ObjAtLayer(25) = 0 THEN
        UO.Mount(target)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- mount=target, il numero 25 si riferisce al proprio livello di carattere. Se già in sella non è necessaria una nuova richiesta.

### Funzionalità completa con attesa limitata

```vb
# Funzionalità completa con attesa limitata
#
# Richieste di montare la montatura/oggetto selezionato.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata, non confrontare il risultato con
# 1/TRUE. Controlla il livello 25 dopo che il server ha risposto.

SUB Main()
    # target - Obiettivi ID. Una richiesta, quindi attendere fino a 20 per 50 ms. TRUE/FALSE restituisce il nostro
    # helper, UO.Mount stesso restituisce Unit.
    # FALSE significa che il livello non è apparso entro questo periodo; è ancora possibile una risposta tardiva del server.

    VAR mounted = TryMount(lasttarget)
    UO.Print("Mounted within one second: " + CStr(mounted))
END SUB

FUNCTION TryMount(target)
    IF UO.ObjAtLayer(25) <> 0 THEN
        RETURN TRUE
    END IF
    IF target = 0 THEN
        RETURN FALSE
    END IF
    UO.Mount(target)
    VAR attempts = 0
    WHILE attempts < 20
        IF UO.ObjAtLayer(25) <> 0 THEN
            RETURN TRUE
        END IF
        WAIT(50)
        attempts = attempts + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- target - Obiettivi ID. Una richiesta, quindi attendere fino a 20 per 50 ms. TRUE/FALSE restituisce il nostro helper, UO.Mount stesso restituisce Unit.
- FALSE significa che il livello non è apparso entro questo periodo; è ancora possibile una risposta tardiva del server.

---

[ru](API-UO-Mount) · [en](API-UO-Mount-en) · [uk](API-UO-Mount-uk) · [de](API-UO-Mount-de) · [fr](API-UO-Mount-fr) · [it](API-UO-Mount-it) · [es](API-UO-Mount-es) · [zh-tw](API-UO-Mount-zh-tw) · [ja](API-UO-Mount-ja) · [ko](API-UO-Mount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
