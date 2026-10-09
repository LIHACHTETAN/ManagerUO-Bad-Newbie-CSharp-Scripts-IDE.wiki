# UO.SetEventProc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Assegna una procedura che il client eseguirà quando uno stato osservato cambia: ad esempio, quando si perde la salute, il mana cambia o appare un nuovo mobile. Permette di separare la reazione dal ciclo principale. La registrazione in sé non attiva nulla: lo script principale deve continuare a eseguire UO.Wait affinché il motore possa confrontare gli stati.

## Sintassi esatta

```text
UO.SetEventProc(Eventname:Any, Procname:Any) -> Unit
```

## Parametri

- `Eventname` — Una stringa con uno dei cinque nomi: ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. Il caso non è importante; è accettabile il prefisso ev, ad esempio evChangeMana. Lo spazio bianco attorno ai bordi viene rimosso. Non esiste un catalogo numerico degli eventi; un nome arbitrario non crea un nuovo evento.
- `Procname` — La stringa è il nome della procedura accessibile caricata SUB senza argomenti obbligatori, ad esempio "OnHealthChanged". Viene passato il nome, non la chiamata tra parentesi. Una riga vuota/spaziata annulla l'iscrizione a questa sottoscrizione. I prefissi compatibili validi "exec " e "_exec " vengono rimossi; È preferibile un nome semplice. La procedura deve essere presente nello script caricato, non essere Private, e superare il test con successo.

## Restituisce

Unit - nessun valore. Chiamata come linea separata, senza VAR result = e senza confronto con True/1. Il completamento della registrazione non conferma che il gestore è stato trovato, avviato o che il server ha eseguito un'azione. Se il nome della procedura non viene trovato nell'evento, la chiamata non avviene.

## Comportamento

- Entrambi gli argomenti sono obbligatori. L'abbonamento è ricorrente: le nuove modifiche rilevate causano nuovi tentativi di avvio. In uno script in esecuzione, un gestore viene assegnato a un nome di evento normalizzato; la nuova registrazione lo sostituisce e aggiorna lo snapshot iniziale. SetEventProc(event, "") annulla l'iscrizione nello stesso script. Per una reazione una tantum, utilizzare SetEvent(event, True, False, "Handler").
- ChangeHitPoints confronta l'attuale HP self con l'istantanea precedente; si attiva sia quando si perde che quando si ripristina la salute. ChangeMana e ChangeStamina reagiscono in modo simile in entrambe le direzioni. Non si tratta solo di danni, consumo di mana o fatica.
- Death viene attivato durante la transizione da vivo a morto. La registrazione di un personaggio già morto non chiama immediatamente il gestore; morire di nuovo dopo la resurrezione può innescarlo nuovamente.
- SeeNewPlayer confronta il set di mobiles caricati, esclusi 0 e self. Il nome non significa testare il giocatore reale: questo include NPC e le creature. Uno o più nuovi serial per controllo provocano un tentativo di avvio. Anche il ritorno dello mobile defunto dal set caricato può essere considerato una nuova apparizione. ID non viene passato al gestore: gli oggetti necessari devono essere trovati separatamente.
- UO.Wait divide l'attesa in intervalli fino a 25 ms e controlla gli eventi dopo ciascuno; Anche Wait(0) esegue un controllo. Si tratta di interrogare lo stato disponibile anziché intercettare ogni pacchetto di rete: i cambiamenti rapidi e i ritorni tra i controlli potrebbero essere persi. In un ciclo di calcolo senza UO.Wait o dopo il completamento di Main non vi è alcun monitoraggio costante.
- L'handler viene lanciato tramite il gestore della procedura, separatamente dallo Main in attesa. Non contare sul completamento sincrono o sulla condivisione di VAR locale. Rilanciare una procedura già in esecuzione e impostarla per impedire la sovrapposizione di procedure potrebbe bloccarne l'avvio. Mantieni i conduttori bassi; Quando è abilitato il divieto di procedure parallele, controlla lo stato direttamente nel loop principale.
- Una sottoscrizione si riferisce a un'istanza di uno script in esecuzione. Spara a Main, chi lo ha creato: il comando con lo stesso nome all'interno di un gestore lanciato separatamente cambierà le proprie iscrizioni. L'annullamento della registrazione non interrompe un gestore già in esecuzione. Utilizzare TRY/FINALLY per output normale o errore gestibile; l'arresto forzato interrompe anche l'ulteriore polling di questo script.
- Un nome evento sconosciuto e non vuoto viene rifiutato con un messaggio di sistema al momento della registrazione. Un nome vuoto non fa nulla. La presenza di un handler viene verificata solo quando attivato; È meglio rilevare in anticipo un errore nel suo nome tramite SubExists e controllare lo script in IDE.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Uno Procname vuoto provoca uno scatto tramite SetEvent. Non vuoto abilita un abbonamento ricorrente.

Restituisce Unit e non chiama il gestore durante la registrazione.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. SetEvent

Normalizza i nomi e salva l'istantanea iniziale tramite CaptureLegacyEventSnapshot.

Un evento non supportato non rimane attivo; il nuovo gestore sostituisce quello vecchio per questo nome.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetEvent`.

#### 3. CaptureLegacyEventSnapshot

Legge HP, mana, stamina, dead e mobiles caricato, esclusi self e 0.

Crea valori iniziali per rilevare le modifiche successive.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CaptureLegacyEventSnapshot`.

#### 4. WaitWithEvents

Suddivide l'attesa in intervalli fino a 25 ms. Dopo ogni chiamata DispatchLegacyEvents; anche l'attesa zero esegue un controllo.

Lo script offre al client la possibilità di aggiornare lo stato e gestire l'annullamento.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitWithEvents`.

#### 5. DispatchLegacyEvents

Confronta la nuova immagine con quella precedente. Per un gruppo di nuovi mobiles è sufficiente un nuovo serial. Aggiorna lo snapshot e verifica la presenza della procedura.

Quando viene rilevata una modifica, chiama bridge.Exec(handler). I parametri dell'evento non vengono passati; rimane l'abbonamento ricorrente.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DispatchLegacyEvents`.

#### 6. Exec

Trova la procedura caricata e la passa al gestore.

Se la procedura non viene trovata, il lancio non avviene.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exec`.

#### 7. RunProcedure

Controlla disponibilità, opzioni, cancellazione e limiti di lancio simultaneo.

Lancio asincrono; Unit non è una conferma che il conduttore abbia completato.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `RunProcedure`.

Di seguito sono riportati gli script autonomi con il corpo completo dei gestori, il tempo di osservazione e la pulizia. Carica un intero esempio; i gestori devono essere visibili nell'elenco delle procedure IDE.


## Esempi

### Monitora i cambiamenti di integrità per 10 secondi

```vb
SUB OnHealthChanged()
    # Eseguito separatamente. Leggiamo di nuovo HP, non vengono ricevuti argomenti.
    VAR hp = UO.HP()
    IF hp < 40 THEN
        UO.Print("Low health: " + CStr(hp) + ". Check healing or retreat.")
    ELSE
        UO.Print("Health changed: " + CStr(hp))
    END IF
END SUB

SUB Main()
    # 40 nel gestore è la soglia che abbiamo selezionato, non un parametro di evento.
    UO.SetEventProc("ChangeHitPoints", "OnHealthChanged")
    TRY
        # 40 * 250 ms = 10 secondi di osservazione.
        FOR tick = 1 TO 40
            UO.Wait(250)
        NEXT
    FINALLY
        UO.SetEventProc("ChangeHitPoints", "")
    END TRY
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ChangeHitPoints osserva HP del suo personaggio. OnHealthChanged - nome SUB sotto/sopra Main nello stesso file caricato. UO.Wait serve eventi; un secondo argomento vuoto disabilita la ripetizione.
- Il conduttore si limita ad avvisare e non seleziona automaticamente il trattamento. Quando si cambia HP 60 → 50 → 70 vengono eseguite due reazioni; Questo non è un contatore di visite.

### Controlla il tuo mana e la tua resistenza durante la preparazione

```vb
SUB OnManaChanged()
    # La soglia stessa della sceneggiatura non garantisce la possibilità di alcun cast.
    IF UO.Mana() < 20 THEN
        UO.Print("Mana below 20: postpone expensive spells")
    END IF
END SUB

SUB OnStaminaChanged()
    IF UO.Stamina() < 10 THEN
        UO.Print("Stamina below 10: consider a movement break")
    END IF
END SUB

SUB Main()
    UO.SetEventProc("evChangeMana", "OnManaChanged")
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged")
    TRY
        FOR tick = 1 TO 20
            UO.Wait(250)
        NEXT
    FINALLY
        # Rimuoviamo entrambi gli abbonamenti dallo stesso Main.
        UO.SetEventProc("ChangeMana", "")
        UO.SetEventProc("ChangeStamina", "")
    END TRY
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- evChangeMana e ChangeMana sono un evento. Esistono due abbonamenti indipendenti e due gestori diversi, non due gestori con lo stesso nome. Le soglie 20 e 10 possono essere modificate.
- L'attesa dura 5 secondi. Viene rilevato anche il ripristino delle risorse, ma IF non emette un avviso quando il valore è già superiore alla soglia.

### Nota il nuovo mobiles, quindi disattiva il monitoraggio

```vb
SUB OnMobileAppeared()
    # Questo non è necessariamente un giocatore e non necessariamente un avversario.
    # Otteniamo l'elenco corrente; non è un elenco di soli nuovi.
    VAR mobiles = UO.GetMobiles()
    UO.Print("Loaded mobiles now: " + CStr(GetArrayLength(mobiles)))
END SUB

SUB Main()
    UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared")
    TRY
        UO.Wait(5000)
    FINALLY
        UO.SetEventProc("SeeNewPlayer", "")
    END TRY
    # Aspettiamo un altro secondo: questo abbonamento non esegue più il gestore.
    UO.Wait(1000)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- SeeNewPlayer rileva la presenza di serial nel set mobiles caricato, incluso NPC. Caricare cinque creature contemporaneamente non garantisce cinque evocazioni.
- GetMobiles() - lettura separata del set corrente, non ID dall'evento. Per selezionare un nemico sono necessarie condizioni esplicite; l'esempio non attacca intenzionalmente nessuno.

---

[ru](API-UO-SetEventProc) · [en](API-UO-SetEventProc-en) · [uk](API-UO-SetEventProc-uk) · [de](API-UO-SetEventProc-de) · [fr](API-UO-SetEventProc-fr) · [it](API-UO-SetEventProc-it) · [es](API-UO-SetEventProc-es) · [zh-tw](API-UO-SetEventProc-zh-tw) · [ja](API-UO-SetEventProc-ja) · [ko](API-UO-SetEventProc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
