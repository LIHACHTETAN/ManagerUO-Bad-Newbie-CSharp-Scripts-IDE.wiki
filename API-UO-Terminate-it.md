# UO.Terminate

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede un arresto di emergenza per la procedura Basic. Senza argomenti, seleziona l'ultima procedura in esecuzione che non è stata ancora interrotta. Con nome si fermano tutte le corse con questo nome; una chiave esatta della forma harvest.sc::Main seleziona una procedura specifica da un file. Per arrestare tutti gli script in generale, viene fornito un UO.TerminateAll() separato.

## Sintassi esatta

```text
UO.Terminate() -> Unit
UO.Terminate(subrutineName:String) -> Unit
```

## Parametri

- `subrutineName` — Stringa opzionale: nome della procedura in esecuzione, ad esempio Harvest; oppure la chiave esatta dalla directory, ad esempio harvest.sc::Main. Il caso non è importante. "all" significa fermare tutti ed equivale a UO.TerminateAll(). Una stringa vuota, come nessun argomento, seleziona l'ultima procedura in esecuzione. Un nome sconosciuto e non vuoto non ferma nulla.

## Restituisce

Unit: il comando non restituisce un numero e non attende il completamento del thread di lavoro. Richiede immediatamente la cancellazione. L'esecuzione si ferma al successivo controllo di annullamento; le pause, i punti di interruzione e le attese integrate vengono interrotte. Le azioni del server già inviate prima dell'annullamento non vengono annullate.

## Comportamento

- UO.Terminate() seleziona una procedura in base all'ordine di esecuzione, non al nome, alla riga dell'editor, all'ora dell'ultima azione o all'ordine di visualizzazione. Anche una procedura in pausa è considerata in esecuzione.
- Vengono selezionate le singole corse. Le normali chiamate a SUB/FUNCTION annidati funzionano nella stessa esecuzione; Quando viene interrotto, l'intera catena di chiamate viene interrotta. Il comando non termina il client o i processi Windows.
- Il target locale appartenente a questa corsa viene cancellato e il restante percorso automatico viene annullato. La cancellazione del movimento viene eseguita sul thread del gioco; se il percorso è già stato sostituito da un altro percorso o utente, il precedente proprietario non lo interrompe. I passaggi inviati al server non vengono richiamati.
- Se crei un nuovo SUB StopLast() e chiami UO.Terminate() da esso, StopLast stesso potrebbe essere l'ultima esecuzione. Per un tasto di scelta rapida di gioco, utilizzare l'azione macro "Basic Command" con il testo UO.Terminate(): tale chiamata viene elaborata direttamente, senza eseguire una procedura aggiuntiva.
- Per associare, apri Impostazioni → Macro, crea una macro, seleziona l'azione Basic Command, inserisci il comando, assegna una scorciatoia da tastiera e salva. Per una procedura specifica, immettere UO.Terminate("Harvest").
- Il comando rimane disponibile quando è abilitata l'impostazione per un avvio simultaneo. Una procedura annullata libera spazio solo dopo che il relativo thread di lavoro è stato cancellato; Prima di ciò, il nuovo lancio viene saltato.
- L'arresto per nome annulla anche i corrispondenti avvii in sospeso. Le procedure completate non vengono modificate. Il cliente segnala nello stato l'assenza di un lancio adeguato. Una chiamata bloccata a un plug-in nativo di terze parti che non supporta la cancellazione non può essere interrotta in modo sicuro interrompendo forzatamente il thread.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. Terminate

Richiede un arresto di emergenza per la procedura Basic. Senza argomenti, seleziona l'ultima procedura in esecuzione che non è stata ancora interrotta. Con nome si fermano tutte le corse con questo nome; una chiave esatta della forma harvest.sc::Main seleziona una procedura specifica da un file. Per arrestare tutti gli script in generale, viene fornito un UO.TerminateAll() separato.

Moduli registrati:
```text
UO.Terminate() -> Unit
UO.Terminate(subrutineName:String) -> Unit
```

UO.Terminate() seleziona una procedura in base all'ordine di esecuzione, non al nome, alla riga dell'editor, all'ora dell'ultima azione o all'ordine di visualizzazione. Anche una procedura in pausa è considerata in esecuzione.

Frammento testato C#:
```csharp
public void Terminate(string subrutineName) => bridge.Terminate(subrutineName);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Terminate`.

#### 2. Terminate

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Vengono selezionate le singole corse. Le normali chiamate a SUB/FUNCTION annidati funzionano nella stessa esecuzione; Quando viene interrotto, l'intera catena di chiamate viene interrotta. Il comando non termina il client o i processi Windows.

Frammento testato C#:
```csharp
public void Terminate() => bridge.Terminate(string.Empty);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Terminate`.

#### 3. Terminate

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il target locale appartenente a questa corsa viene cancellato e il restante percorso automatico viene annullato. La cancellazione del movimento viene eseguita sul thread del gioco; se il percorso è già stato sostituito da un altro percorso o utente, il precedente proprietario non lo interrompe. I passaggi inviati al server non vengono richiamati.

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

Unit: il comando non restituisce un numero e non attende il completamento del thread di lavoro. Richiede immediatamente la cancellazione. L'esecuzione si ferma al successivo controllo di annullamento; le pause, i punti di interruzione e le attese integrate vengono interrotte. Le azioni del server già inviate prima dell'annullamento non vengono annullate.


## Esempi

### Tasto di scelta rapida per l'ultima procedura in esecuzione

```text
UO.Terminate()
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti: vengono usate parentesi vuote. Incolla questa riga nell'azione macro Basic Command, quindi assegna un tasto.
- Se viene lanciato prima Harvest e poi Heal, la prima pressione annullerà Heal. La pressione successiva può annullare Harvest. Premendo nuovamente non si riprende una corsa interrotta.
- Questo esempio è il testo del comando per una macro. Non racchiuderlo in un SUB StopLast() separato se è necessario interrompere uno script precedentemente eseguito.

### Interrompi la raccolta per nome, lasciando altre procedure

```vb
# Interrompi la raccolta per nome, lasciando altre procedure
#
# Richiede un arresto di emergenza per la procedura Basic. Senza argomenti, seleziona l'ultimo in esecuzione
# un procedimento che non si è ancora fermato. Con nome si fermano tutte le corse con questo nome;
# una chiave esatta della forma harvest.sc::Main seleziona una procedura specifica da un file. Smettere del tutto
# Tutti gli script hanno un UO.TerminateAll() separato.
#
# Unit: il comando non restituisce un numero e non attende il completamento del thread di lavoro. Lei immediatamente
# richiede la cancellazione. L'esecuzione si ferma al successivo controllo di annullamento; pause, punti
# le fermate e le attese predefinite vengono interrotte. Le azioni del server già inviate prima dell'annullamento non lo sono
# tornare indietro.

# L'unico parametro subrutineName riceve il valore procedureName, cioè la stringa Harvest.
# Tutte le procedure eseguite contemporaneamente con il nome Harvest ricevono la cancellazione, anche da diverse
# file. Una procedura con un nome diverso, ad esempio Heal, continua ad essere eseguita.
# Print indica che è stata inviata una richiesta di annullamento, anziché confermare che tutti i thread sono stati completati. Questo
# il servizio SUB deve poter essere avviato; quando il divieto parallelo è abilitato
# procedure, utilizzare lo stesso UO.Terminate("Harvest") direttamente nella macro di comando.

SUB StopHarvest()
    VAR procedureName = 'Harvest'
    UO.Terminate(procedureName)
    UO.Print('Cancellation requested for Harvest')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'unico parametro subrutineName riceve il valore procedureName, cioè la stringa Harvest.
- Tutte le procedure eseguite contemporaneamente con il nome Harvest ricevono la cancellazione, anche da file diversi. Una procedura con un nome diverso, come Heal, continua ad essere eseguita.
- Print indica che è stata inviata una richiesta di annullamento, anziché confermare che tutti i thread sono stati completati. Questa utilità SUB deve essere in grado di avviarsi; quando è abilitato il divieto di procedure parallele, utilizzare lo stesso UO.Terminate("Harvest") direttamente nella macro di comando.

### Seleziona Main solo da un file specifico

```vb
# Seleziona Main solo da un file specifico
#
# Richiede un arresto di emergenza per la procedura Basic. Senza argomenti, seleziona l'ultimo in esecuzione
# un procedimento che non si è ancora fermato. Con nome si fermano tutte le corse con questo nome;
# una chiave esatta della forma harvest.sc::Main seleziona una procedura specifica da un file. Smettere del tutto
# Tutti gli script hanno un UO.TerminateAll() separato.
#
# Unit: il comando non restituisce un numero e non attende il completamento del thread di lavoro. Lei immediatamente
# richiede la cancellazione. L'esecuzione si ferma al successivo controllo di annullamento; pause, punti
# le fermate e le attese predefinite vengono interrotte. Le azioni del server già inviate prima dell'annullamento non lo sono
# tornare indietro.

# Il parametro subrutineName ottiene la chiave completa harvest.sc::Main: nome del file relativo a Autoload,
# due due punti e il nome della procedura.
# Sostituisci la chiave di esempio con la chiave esatta della tua procedura. Per il secondo annuncio con lo stesso nome
# la directory può contenere il suffisso #2.
# Questa chiave non corrisponde a heal.sc::Main: l'altro file rimane in esecuzione. Se la chiave non viene trovata,
# non viene selezionata alcuna procedura casuale.

SUB StopOneFile()
    VAR procedureKey = 'harvest.sc::Main'
    UO.Terminate(procedureKey)
    UO.Print('Cancellation requested: ' + procedureKey)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il parametro subrutineName riceve la chiave completa harvest.sc::Main: il nome del file relativo a Autoload, due due punti e il nome della procedura.
- Sostituisci la chiave di esempio con la chiave esatta della tua procedura. Per il secondo annuncio con lo stesso nome, la directory può contenere il suffisso #2.
- Questa chiave non corrisponde a heal.sc::Main: l'altro file rimane in esecuzione. Se la chiave non viene trovata, non viene selezionata alcuna procedura casuale.

### Modulo console compatibile tramite Exec

```vb
# Modulo console compatibile tramite Exec
#
# Richiede un arresto di emergenza per la procedura Basic. Senza argomenti, seleziona l'ultimo in esecuzione
# un procedimento che non si è ancora fermato. Con nome si fermano tutte le corse con questo nome;
# una chiave esatta della forma harvest.sc::Main seleziona una procedura specifica da un file. Smettere del tutto
# Tutti gli script hanno un UO.TerminateAll() separato.
#
# Unit: il comando non restituisce un numero e non attende il completamento del thread di lavoro. Lei immediatamente
# richiede la cancellazione. L'esecuzione si ferma al successivo controllo di annullamento; pause, punti
# le fermate e le attese predefinite vengono interrotte. Le azioni del server già inviate prima dell'annullamento non lo sono
# tornare indietro.

# UO.Exec riceve un parametro stringa command. All'interno della riga terminate c'è un comando e Harvest
# - il suo unico argomento con il nome della procedura.
# Questa è la stessa richiesta di arresto di UO.Terminate("Harvest"). Nella chat di gioco con standard
# il prefisso è ,terminate Harvest.
# Non aggiungere il nome del file invece del nome della procedura senza ::; separatore. per una selezione precisa
# utilizzare la forma dell'esempio precedente.

SUB StopGathering()
    VAR command = 'terminate Harvest'
    UO.Exec(command)
    UO.Print('Stop command sent')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- UO.Exec riceve un parametro stringa command. All'interno della riga terminate c'è un comando e Harvest è il suo unico argomento con il nome della procedura.
- Questa è la stessa richiesta di arresto di UO.Terminate("Harvest"). Nella chat di gioco, il prefisso standard è terminate Harvest.
- Non aggiungere il nome del file invece del nome della procedura senza ::; separatore. Per una selezione precisa, utilizzare il modulo dell'esempio precedente.

---

[ru](API-UO-Terminate) · [en](API-UO-Terminate-en) · [uk](API-UO-Terminate-uk) · [de](API-UO-Terminate-de) · [fr](API-UO-Terminate-fr) · [it](API-UO-Terminate-it) · [es](API-UO-Terminate-es) · [zh-tw](API-UO-Terminate-zh-tw) · [ja](API-UO-Terminate-ja) · [ko](API-UO-Terminate-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
