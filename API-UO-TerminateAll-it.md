# UO.TerminateAll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede un arresto di emergenza di tutti gli script Basic attivi per questo client: procedure individuali, script regolari, Autoload ed esempi integrati. Annulla le procedure in sospeso, comprese quelle in attesa di preparare un file e riavviare il debugger, in modo che non vengano eseguite dopo essere state arrestate.

## Sintassi esatta

```text
UO.TerminateAll() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit: nessun risultato. Il comando richiede l'annullamento di tutte le esecuzioni correnti e restituisce il controllo al codice chiamante se non è stato annullato. I thread di lavoro vengono ripuliti dopo l'attivazione dei controlli di annullamento.

## Comportamento

- La sintassi esatta è UO.TerminateAll(), senza spazi all'interno del nome e senza argomenti. UO.Terminate("all") è supportato come voce alternativa compatibile.
- Interrompe le procedure in esecuzione, le procedure sospese manualmente e con punti di interruzione, le attese integrate e le esecuzioni ritardate registrate. Richiamare quando non c'è lavoro è sicuro.
- La rimozione delle attrazioni locali e dei percorsi automatici tiene conto dei loro proprietari. Il percorso rimanente dello script interrotto viene annullato nel thread del gioco; il nuovo percorso dell'utente che lo ha sostituito viene salvato. I pacchetti motion già inviati non verranno annullati.
- Se chiami un comando da uno SUB in esecuzione, anche questo SUB viene annullato: le righe dopo TerminateAll() non devono essere eseguite. Il client condiviso e la relativa connessione di rete continuano a funzionare.
- La casella di controllo per un avvio simultaneo non blocca il comando. Per evitare che la chiave di emergenza dipenda dal lancio di un altro SUB, utilizzare l'azione macro Basic Command con il testo UO.TerminateAll().
- Il comando si applica agli script Basic di questo client. Non disattiva i singoli servizi AutoLoot/AutoBuy/AutoSell in Bad Newbie e non influisce su nessun altro client in esecuzione.
- Annulla non ripristina le azioni già inviate al server. Il codice del plug-in nativo di terze parti senza supporto per la cancellazione non può essere distrutto in modo sicuro insieme allo streaming. Sono consentiti nuovi avvii espliciti dopo l'esecuzione del comando; quando la casella è abilitata, aspettano che lo spazio si liberi, nel senso che il tentativo viene saltato anziché messo in coda fino al completamento della pulizia.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. TerminateAll

Richiede un arresto di emergenza di tutti gli script Basic attivi per questo client: procedure individuali, script regolari, Autoload ed esempi integrati. Annulla le procedure in sospeso, comprese quelle in attesa di preparare un file e riavviare il debugger, in modo che non vengano eseguite dopo essere state arrestate.

Moduli registrati:
```text
UO.TerminateAll() -> Unit
```

La sintassi esatta è UO.TerminateAll(), senza spazi all'interno del nome e senza argomenti. UO.Terminate("all") è supportato come voce alternativa compatibile.

Frammento testato C#:
```csharp
public void TerminateAll() => bridge.Terminate("all");
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `TerminateAll`.

#### 2. Terminate

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Interrompe le procedure in esecuzione, le procedure sospese manualmente e con punti di interruzione, le attese integrate e le esecuzioni ritardate registrate. Richiamare quando non c'è lavoro è sicuro.

Frammento testato C#:
```csharp
public void Terminate(string subrutineName)
        {
            // Control operations must not wait on the game thread or a paused worker.
            _manager.TerminateProcedures(subrutineName);
            _cancellationToken.ThrowIfCancellationRequested();
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Terminate`.

Unit: nessun risultato. Il comando richiede l'annullamento di tutte le esecuzioni correnti e restituisce il controllo al codice chiamante se non è stato annullato. I thread di lavoro vengono ripuliti dopo l'attivazione dei controlli di annullamento.


## Esempi

### Assegnare una chiave di emergenza generale

```text
UO.TerminateAll()
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono parametri. Incolla la riga nella macro con l'azione Basic Command, assegna una comoda scorciatoia da tastiera e salva.
- Facendo clic su di esso si invia la cancellazione direttamente a tutti gli script. Non viene creato alcun SUB aggiuntivo, quindi la disabilitazione delle procedure simultanee non interferisce con l'arresto.
- Lo stesso comando è disponibile in chat: ,terminateall con il prefisso standard virgola.

### Impedisce a tutti gli script di controllare all'interno di uno script funzionante

```vb
# Impedisce a tutti gli script di controllare all'interno di uno script funzionante
#
# Richiede un arresto di emergenza di tutti gli script Basic attivi di questo client: individuale
# procedure, script regolari, Autoload ed esempi integrati. Annulla i lanci in sospeso
# routine, comprese quelle in attesa di preparare il file e riavviare il debugger in modo che non lo facciano
# iniziato dopo l'interruzione.
#
# Unit: nessun risultato. Il comando richiede l'annullamento di tutte le esecuzioni correnti e restituisce il controllo
# al codice chiamante, a meno che non sia stato cancellato esso stesso. I thread di lavoro vengono ripuliti dopo
# attivando i loro controlli di cancellazione.

SUB Main()
    # TerminateAll non ha parametri. La condizione UO.Dead() controlla la morte del personaggio prima della successiva
    # iterazione.
    # Quando la condizione è soddisfatta, sia l'attuale Main che le restanti esecuzioni di Basic vengono annullate. Messaggio Print
    # situato prima dell'arresto, perché dopo di esso il codice per questa procedura si interrompe.
    # WAIT(250) specifica la pausa 250 in millisecondi tra i controlli in questo esempio. Il comando di arresto no
    # cambia la durata delle normali pause dello script.

    VAR cycle
    FOR cycle = 1 TO 10
        IF UO.Dead() THEN
            UO.Print('Character is dead: stopping all Basic scripts')
            UO.TerminateAll()
        END IF
        # Qui è dove viene eseguita un'iterazione sicura del tuo lavoro.
        WAIT(250)
    NEXT
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- TerminateAll non ha parametri. La condizione UO.Dead() verifica la morte del personaggio prima dell'iterazione successiva.
- Quando la condizione è soddisfatta, sia l'attuale Main che le restanti esecuzioni di Basic vengono annullate. Il messaggio Print si trova prima dell'arresto, poiché dopo di esso il codice per questa procedura si interrompe.
- WAIT(250) specifica la pausa 250 in millisecondi tra i controlli in questo esempio. Il comando stop non modifica la lunghezza delle normali pause dello script.

### Forma compatibile con all

```vb
# Forma compatibile con all
#
# Richiede un arresto di emergenza di tutti gli script Basic attivi di questo client: individuale
# procedure, script regolari, Autoload ed esempi integrati. Annulla i lanci in sospeso
# routine, comprese quelle in attesa di preparare il file e riavviare il debugger in modo che non lo facciano
# iniziato dopo l'interruzione.
#
# Unit: nessun risultato. Il comando richiede l'annullamento di tutte le esecuzioni correnti e restituisce il controllo
# al codice chiamante, a meno che non sia stato cancellato esso stesso. I thread di lavoro vengono ripuliti dopo
# attivando i loro controlli di cancellazione.

# Questa notazione alternativa utilizza UO.Terminate con un parametro subrutineName="all".
# Questo è l'equivalente di UO.TerminateAll().
# La stringa all è un valore speciale, non il nome della procedura che deve essere dichiarata. Annullato
# e EmergencyStop.
# Per la chiave di gioco di emergenza, utilizza il comando di una riga del primo esempio: separa
# la stessa procedura EmergencyStop è soggetta al divieto di corse parallele.

SUB EmergencyStop()
    UO.Print('Stopping all Basic scripts')
    UO.Terminate('all')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Questa notazione alternativa utilizza UO.Terminate con un parametro subrutineName="all". Questo è l'equivalente di UO.TerminateAll().
- La stringa all è un valore speciale, non il nome della procedura che deve essere dichiarata. Anche EmergencyStop viene cancellato.
- Per la chiave di gioco di emergenza, utilizzare il comando a riga singola del primo esempio: la procedura separata EmergencyStop è essa stessa soggetta al divieto di esecuzioni parallele.

### Arresta il funzionamento generale se un oggetto richiesto non è più disponibile

```vb
# Arresta il funzionamento generale se un oggetto richiesto non è più disponibile
#
# Richiede un arresto di emergenza di tutti gli script Basic attivi di questo client: individuale
# procedure, script regolari, Autoload ed esempi integrati. Annulla i lanci in sospeso
# routine, comprese quelle in attesa di preparare il file e riavviare il debugger in modo che non lo facciano
# iniziato dopo l'interruzione.
#
# Unit: nessun risultato. Il comando richiede l'annullamento di tutte le esecuzioni correnti e restituisce il controllo
# al codice chiamante, a meno che non sia stato cancellato esso stesso. I thread di lavoro vengono ripuliti dopo
# attivando i loro controlli di cancellazione.

# GetSerial salva serial dell'oggetto richiesto, qui il proprio zaino. Exists=0
# significa che questo oggetto è attualmente sconosciuto al client.
# TerminateAll viene chiamato senza argomenti solo quando la condizione selezionata viene violata. Questa politica
# interrompe tutte le procedure, non solo il lavoro con questo zaino.
# Innanzitutto viene visualizzato il motivo dell'arresto. Una volta effettuata la richiesta di cancellazione, viene chiusa anche la procedura in corso;
# non si può contare sull'azione successiva.

SUB GuardBackpack()
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) = 0 THEN
        UO.Print('Required backpack is unavailable: stopping all scripts')
        UO.TerminateAll()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- GetSerial salva serial dell'oggetto richiesto, qui il proprio zaino. Exists=0 significa che questo oggetto è attualmente sconosciuto al client.
- TerminateAll viene chiamato senza argomenti solo quando la condizione selezionata viene violata. Questa politica interrompe tutte le procedure, non solo il lavoro su un determinato zaino.
- Innanzitutto viene visualizzato il motivo dell'arresto. Una volta effettuata la richiesta di cancellazione, viene chiusa anche la procedura in corso; non si può contare sull'azione successiva.

---

[ru](API-UO-TerminateAll) · [en](API-UO-TerminateAll-en) · [uk](API-UO-TerminateAll-uk) · [de](API-UO-TerminateAll-de) · [fr](API-UO-TerminateAll-fr) · [it](API-UO-TerminateAll-it) · [es](API-UO-TerminateAll-es) · [zh-tw](API-UO-TerminateAll-zh-tw) · [ja](API-UO-TerminateAll-ja) · [ko](API-UO-TerminateAll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
