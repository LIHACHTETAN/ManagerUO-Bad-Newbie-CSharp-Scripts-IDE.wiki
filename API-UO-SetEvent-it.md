# UO.SetEvent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Abilita o disabilita il monitoraggio dei cambiamenti nello stato del personaggio e ti consente di selezionare una reazione una tantum o ripetuta. Ad esempio, puoi annullare gli target rimanenti una volta dopo la morte o ricevere avvisi di resistenza bassa. Il gestore è specificato separatamente dalla condizione; lo script principale dovrebbe continuare a eseguire UO.Wait.

## Sintassi esatta

```text
UO.SetEvent(name:Any, stateValue:Any) -> Unit
UO.SetEvent(name:Any, stateValue:Any, repeatOrHandler:Any) -> Unit
UO.SetEvent(nameValue:Any, stateValue:Any, repeatValue:Any, subNameValue:Any) -> Unit
```

## Parametri

- `name` — Una stringa con uno dei cinque nomi: ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. Il caso non è importante; è accettabile il prefisso ev, ad esempio evChangeMana. Lo spazio bianco attorno ai bordi viene rimosso. Non esiste un catalogo numerico degli eventi; un nome arbitrario non crea un nuovo evento.
- `nameValue` — Stesso nome evento di name; questo è il nome del primo parametro in una forma a quattro argomenti, non un valore facoltativo.
- `stateValue` — True/1 attiva la sorveglianza, False/0 annulla l'iscrizione. Passa valori booleani senza virgolette. In una conversione numerica, qualsiasi numero intero diverso da zero include un'osservazione. La disabilitazione non attende né arresta un gestore già in esecuzione.
- `repeatOrHandler` — Il terzo argomento ha due scopi. Una stringa non numerica non vuota, come "OnManaChanged", specifica un gestore di ripetizione automatica. Numero/Boolean specifica solo la ripetizione: False/0 — un'operazione, True/1 — ripetizione; nessun gestore è assegnato in questo modulo. Anche la stringa "1" è numerica e non è il nome della procedura. Per un gestore occasionale, utilizzare quattro argomenti.
- `repeatValue` — In un modulo con quattro argomenti: False/0 — elimina l'abbonamento dopo la prima transizione rilevata, True/1 — lascialo per le modifiche successive. Un abbonamento una tantum viene annullato anche quando il gestore non viene trovato o il gestore ne rifiuta il lancio; Non confondere il rilevamento di un evento con il completamento con successo di una procedura.
- `subNameValue` — La stringa è il nome della procedura accessibile caricata SUB senza argomenti obbligatori, ad esempio "OnHealthChanged". Viene passato il nome, non la chiamata tra parentesi. Una stringa vuota/spazi bianchi con stateValue=True consente l'osservazione SENZA un gestore. Per disabilitare, passare stateValue=False. I prefissi compatibili validi "exec " e "_exec " vengono rimossi; È preferibile un nome semplice. La procedura deve essere presente nello script caricato, non essere Private, e superare il test con successo.

## Restituisce

Unit - nessun valore. Chiamata come linea separata, senza VAR result = e senza confronto con True/1. Il completamento della registrazione non conferma che il gestore è stato trovato, avviato o che il server ha eseguito un'azione. Se il nome della procedura non viene trovato nell'evento, la chiamata non avviene.

## Comportamento

- Due argomenti: False disabilita l'evento; True consente un'osservazione ripetibile senza gestore. Qualsiasi procedura con un nome corrispondente non viene sostituita automaticamente. Questo modulo non restituisce alcun rilievo e non sostituisce il controllo HP/Mana/Dead.
- Tre argomenti: una stringa non vuota, non riconosciuta come numero intero, trattata come un nome di procedura e comprendente la ripetizione; valore numerico/Boolean specifica repeat senza un gestore. Per uno scenario di lavoro chiaro, passa il nome SUB o utilizza tutti e quattro gli argomenti.
- I quattro argomenti specificano esplicitamente il nome dell'evento, l'abilitazione, la ripetizione e il gestore. Entrambi i parametri booleani sono scritti senza virgolette. FALSE/0 = one-shot: l'abbonamento viene annullato dopo la prima transizione rilevata, non dopo la fine del gestore.
- La nuova registrazione di un evento sostituisce le sue impostazioni precedenti e ricorda lo stato corrente come nuovo punto di riferimento. Le sottoscrizioni SetEvent e SetEventProc a un nome normalizzato all'interno di uno script utilizzano un record e non si accumulano.
- ChangeHitPoints confronta l'attuale HP self con l'istantanea precedente; si attiva sia quando si perde che quando si ripristina la salute. ChangeMana e ChangeStamina reagiscono in modo simile in entrambe le direzioni. Non si tratta solo di danni, consumo di mana o fatica.
- Death viene attivato durante la transizione da vivo a morto. La registrazione di un personaggio già morto non chiama immediatamente il gestore; morire di nuovo dopo la resurrezione può innescarlo nuovamente.
- SeeNewPlayer confronta il set di mobiles caricati, esclusi 0 e self. Il nome non significa testare il giocatore reale: questo include NPC e le creature. Uno o più nuovi serial per controllo provocano un tentativo di avvio. Anche il ritorno dello mobile defunto dal set caricato può essere considerato una nuova apparizione. ID non viene passato al gestore: gli oggetti necessari devono essere trovati separatamente.
- UO.Wait divide l'attesa in intervalli fino a 25 ms e controlla gli eventi dopo ciascuno; Anche Wait(0) esegue un controllo. Si tratta di interrogare lo stato disponibile anziché intercettare ogni pacchetto di rete: i cambiamenti rapidi e i ritorni tra i controlli potrebbero essere persi. In un ciclo di calcolo senza UO.Wait o dopo il completamento di Main non vi è alcun monitoraggio costante.
- L'handler viene lanciato tramite il gestore della procedura, separatamente dallo Main in attesa. Non contare sul completamento sincrono o sulla condivisione di VAR locale. Rilanciare una procedura già in esecuzione e impostarla per impedire la sovrapposizione di procedure potrebbe bloccarne l'avvio. Mantieni i conduttori bassi; Quando è abilitato il divieto di procedure parallele, controlla lo stato direttamente nel loop principale.
- Una sottoscrizione si riferisce a un'istanza di uno script in esecuzione. Spara a Main, chi lo ha creato: il comando con lo stesso nome all'interno di un gestore lanciato separatamente cambierà le proprie iscrizioni. L'annullamento della registrazione non interrompe un gestore già in esecuzione. Utilizzare TRY/FINALLY per output normale o errore gestibile; l'arresto forzato interrompe anche l'ulteriore polling di questo script.
- Un nome evento sconosciuto e non vuoto viene rifiutato con un messaggio di sistema al momento della registrazione. Un nome vuoto non fa nulla. La presenza di un handler viene verificata solo quando attivato; È meglio rilevare in anticipo un errore nel suo nome tramite SubExists e controllare lo script in IDE.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. SetEvent

Normalizza i nomi e salva l'istantanea iniziale tramite CaptureLegacyEventSnapshot.

Un evento non supportato non rimane attivo; il nuovo gestore sostituisce quello vecchio per questo nome.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetEvent`.

#### 2. CaptureLegacyEventSnapshot

Legge HP, mana, stamina, dead e mobiles caricato, esclusi self e 0.

Crea valori iniziali per rilevare le modifiche successive.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CaptureLegacyEventSnapshot`.

#### 3. WaitWithEvents

Suddivide l'attesa in intervalli fino a 25 ms. Dopo ogni chiamata DispatchLegacyEvents; anche l'attesa zero esegue un controllo.

Lo script offre al client la possibilità di aggiornare lo stato e gestire l'annullamento.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitWithEvents`.

#### 4. DispatchLegacyEvents

Confronta la nuova immagine con quella precedente. Per un gruppo di nuovi mobiles è sufficiente un nuovo serial. Aggiorna lo snapshot e verifica la presenza della procedura.

Quando viene rilevata una modifica, chiama bridge.Exec(handler). I parametri dell'evento non vengono passati; rimane l'abbonamento ricorrente.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DispatchLegacyEvents`.

#### 5. Exec

Trova la procedura caricata e la passa al gestore.

Se la procedura non viene trovata, il lancio non avviene.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exec`.

#### 6. RunProcedure

Controlla disponibilità, opzioni, cancellazione e limiti di lancio simultaneo.

Lancio asincrono; Unit non è una conferma che il conduttore abbia completato.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `RunProcedure`.

I moduli con due e tre argomenti vengono ridotti a SetEvent(name, state, repeat, handler). Gli esempi seguenti contengono tutti i gestori e disabilitano le sottoscrizioni all'uscita.


## Esempi

### Annulla target incompiuto una volta dopo la morte

```vb
SUB OnFirstDeath()
    # Il gestore viene eseguito separatamente e non riceve argomenti.
    IF UO.Targeting() THEN
        UO.CancelTarget()
        UO.Print("Death detected: active targeting cancelled")
    ELSE
        UO.Print("Death detected: no active target")
    END IF
END SUB

SUB Main()
    # True - abilita; False - solo il primo cambiamento vivo -> morto.
    UO.SetEvent("Death", True, False, "OnFirstDeath")
    TRY
        UO.Wait(8000)
    FINALLY
        # È utile anche se non ci fosse alcun decesso: non lasciamo attivo l'abbonamento.
        UO.SetEvent("Death", False)
    END TRY
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'osservazione dura otto secondi. Death non chiama immediatamente un gestore per un personaggio già morto. Il secondo evento di morte dopo la resurrezione non viene più elaborato in questo esempio.
- Il gestore controlla il cursore attivo del target al momento dell'esecuzione e solo allora chiama CancelTarget. In questo esempio una coda preparata senza cursore attivo non viene annullata. Lo script non resuscita il personaggio, non interrompe tutti gli script e non termina Main. Non eseguire l'esempio se desideri mantenere attivo il target.

### Avvertenza sulla resistenza ripetuta: forma breve

```vb
SUB OnFatigue()
    # Evento indica qualsiasi modifica e IF seleziona un valore basso.
    VAR staminaNow = UO.Stamina()
    IF staminaNow < 10 THEN
        UO.Print("Stamina is " + CStr(staminaNow) + ": consider resting")
    END IF
END SUB

SUB Main()
    # La stringa nel terzo argomento specifica SUB; ripetizione abilitata.
    UO.SetEvent("evChangeStamina", True, "OnFatigue")
    TRY
        FOR tick = 1 TO 24
            UO.Wait(250)
        NEXT
    FINALLY
        # evChangeStamina e ChangeStamina sono un nome normalizzato.
        UO.SetEvent("ChangeStamina", False)
    END TRY
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 24 × 250 ms - sei secondi. 10 è la nostra soglia nel gestore, non l'argomento aggiuntivo SetEvent. Anche l'aumento della resistenza è causato dal conduttore, ma con un valore da 10 il messaggio non viene visualizzato.
- True, "OnFatigue" differisce da True, True: quest'ultima opzione specifica la ripetizione senza procedura. Lo script non aumenta la resistenza né modifica la velocità del server.

### Cambia gestore di mana senza accumulare abbonamenti

```vb
SUB OnManaLog()
    UO.Print("Mana now: " + CStr(UO.Mana()))
END SUB

SUB OnLowMana()
    # Nella seconda fase avvertiamo solo di un valore basso.
    IF UO.Mana() < 20 THEN
        UO.Print("Mana below 20: check the cost before casting")
    END IF
END SUB

SUB Main()
    UO.SetEvent("ChangeMana", True, True, "OnManaLog")
    TRY
        UO.Wait(2000)
        # Sostituire il manipolatore; OnManaLog non si avvia più.
        UO.SetEvent("ChangeMana", True, True, "OnLowMana")
        UO.Wait(3000)
    FINALLY
        UO.SetEvent("ChangeMana", False)
    END TRY
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Per i primi due secondi, ogni modifica rilevata attiva OnManaLog. Per i successivi tre secondi viene utilizzato OnLowMana. La registrazione di un secondo gestore non lo attiva di per sé.
- La sostituzione non interrompe la vecchia procedura già in esecuzione. Questi gestori brevi non utilizzano le variabili locali Main. Se l'imposizione di procedure è vietata, il gestore può rifiutare il lancio: per questa modalità, controlla Mana direttamente in Main.

---

[ru](API-UO-SetEvent) · [en](API-UO-SetEvent-en) · [uk](API-UO-SetEvent-uk) · [de](API-UO-SetEvent-de) · [fr](API-UO-SetEvent-fr) · [it](API-UO-SetEvent-it) · [es](API-UO-SetEvent-es) · [zh-tw](API-UO-SetEvent-zh-tw) · [ja](API-UO-SetEvent-ja) · [ko](API-UO-SetEvent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
