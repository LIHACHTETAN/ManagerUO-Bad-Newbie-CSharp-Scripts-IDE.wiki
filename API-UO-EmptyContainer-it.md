# UO.EmptyContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Trasferisce tutto il contenuto diretto di una cassa, una borsa o un cadavere nel contenitore specificato. Il primo parametro è sempre il ritardo in millisecondi. Se non viene specificata alcuna origine, viene visualizzato un ambito locale: selezionare il contenitore di origine. La destinazione predefinita è lo zaino del personaggio attuale.

## Sintassi esatta

```text
UO.EmptyContainer(delay:Any) -> Integer
UO.EmptyContainer(delay:Any, source:Any) -> Integer
UO.EmptyContainer(delay:Any, source:Any, destination:Any) -> Integer
```

## Parametri

- `delay` — Primo parametro richiesto: ritardo tra i trasferimenti, in millisecondi. Ad esempio 350 - 0,35 secondi. Vengono utilizzati valori interi; quelli negativi si riducono a 0. GrabDelay non viene aggiunto separatamente a questo ritardo. L'ultima pausa viene salvata in modo che la riga successiva non superi l'ultima richiesta.
- `source` — Secondo parametro facoltativo: serial del contenitore di origine, una stringa numerica/hex o il nome dell'oggetto salvato. Sono supportati lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my. Se il parametro manca o è uguale a 0, viene visualizzato un mirino. Seleziona un oggetto contenitore o un cadavere; Esc annulla l'azione.
- `destination` — Il terzo parametro facoltativo è serial o il nome salvato del contenitore di destinazione. backpack/self/my seleziona lo zaino del personaggio. receiving/catchbag seleziona il contenitore SetCatchBag installato (o lo zaino, se non installato). lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sono validi se si risolvono in un contenitore accessibile. Un alias sconosciuto o non impostato genera un errore. Se il parametro non è specificato viene utilizzato lo zaino; l'impostazione receiving container non sostituisce questa scelta. La destinazione deve esistere ed essere diversa da source. Terra/0 non è un container di destinazione valido qui.

## Restituisce

Integer: 1 se la sorgente non era vuota e poteva essere inviata una richiesta di trasferimento per ciascuna voce diretta selezionata; 0 su origine vuota, annullamento dell'ambito, destinazione non valida, timeout di caricamento o errore di invio parziale/totale. Questo è il risultato delle richieste del client, non una garanzia di svuotamento confermato dal server.

## Comportamento

- Forme esatte: EmptyContainer(delay), EmptyContainer(delay, source), EmptyContainer(delay, source, destination). Nella chat di gioco con il prefisso standard: ,emptycontainer 350; dalla sceneggiatura: UO.EmptyContainer(350).
- Durante la mira, il comando attende la selezione, l'annullamento o l'arresto di emergenza. Il client continua ad aggiornare l'immagine e la rete. Esc non invia alcun riporto, non utilizza il vecchio oggetto e restituisce 0. Se un'altra vista sostituisce questa selezione, anche l'azione viene annullata.
- Se il contenuto non è stato ancora scaricato, il client apre il sorgente e attende fino a 3000 ms affinché il server risponda. Il contenuto nascosto al client non può essere trasferito senza ottenere i dati del server. Un forziere inaccessibile/troppo lontano o un ban da parte di un server comporteranno un fallimento invece della selezione di un altro contenitore.
- Dopo aver ricevuto i dati, viene creato un elenco di elementi diretti. Ogni stack viene migrato nella sua interezza, con una richiesta di acquisizione e reimpostazione alla volta. La borsa allegata viene trasportata interamente; i suoi contenuti non vengono cercati separatamente. I nuovi elementi aggiunti in seguito non sono inclusi nell'elenco corrente.
- Prima di ogni richiesta viene ricontrollato che l'articolo sia ancora nel contenitore originale. Non è possibile nidificare un contenitore all'interno di se stesso o del proprio figlio. Se il cursore è occupato da un altro elemento, il comando non lo ripristina per tuo conto.
- Un contenitore di destinazione mancante non viene sostituito da uno zaino. Il risultato 1 non significa che il server abbia accettato tutte le azioni: se necessario, controllare il contenuto dopo aver aggiornato il server. Un arresto di emergenza interrompe l'attesa; Le azioni già inviate non vengono annullate.
- Un nome memorizzato sconosciuto o un formato di argomento non valido causa l'errore API anziché restituire 0. Distinguerlo da un oggetto mancante serial valido: per questo l'operazione restituisce 0.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Trasferisce tutto il contenuto diretto di una cassa, una borsa o un cadavere nel contenitore specificato. Il primo parametro è sempre il ritardo in millisecondi. Se non viene specificata alcuna origine, viene visualizzato un ambito locale: selezionare il contenitore di origine. La destinazione predefinita è lo zaino del personaggio attuale. Forme esatte: EmptyContainer(delay), EmptyContainer(delay, source), EmptyContainer(delay, source, destination). Nella chat di gioco con il prefisso standard: ,emptycontainer 350; dalla sceneggiatura: UO.EmptyContainer(350). Durante la mira, il comando attende la selezione, l'annullamento o l'arresto di emergenza. Il client continua ad aggiornare l'immagine e la rete. Esc non invia trasferimenti, non utilizza il vecchio oggetto e restituisce 0. Se un'altra vista sostituisce questa selezione, anche l'azione viene annullata. Se il contenuto non è stato ancora scaricato, il client apre il sorgente e attende una risposta dal server fino a 3000 ms. Il contenuto nascosto al client non può essere trasferito senza ottenere i dati del server. Un forziere inaccessibile/troppo lontano o un ban da parte di un server comporteranno un fallimento invece della selezione di un altro contenitore. Dopo aver ricevuto i dati, viene creato un elenco di elementi diretti. Ogni stack viene migrato nella sua interezza, con una richiesta di acquisizione e reimpostazione alla volta. La borsa allegata viene trasportata interamente; i suoi contenuti non vengono cercati separatamente. I nuovi elementi aggiunti in seguito non sono inclusi nell'elenco corrente. Prima di ogni richiesta viene ricontrollato che l'articolo sia ancora nel contenitore originale. Non è possibile nidificare un contenitore all'interno di se stesso o del proprio figlio. Se il cursore è occupato da un altro elemento, il comando non lo ripristina per tuo conto. Un contenitore di destinazione mancante non viene sostituito da uno zaino. Il risultato 1 non significa che il server abbia accettato tutte le azioni: se necessario, controllare il contenuto dopo aver aggiornato il server. Un arresto di emergenza interrompe l'attesa; Le azioni già inviate non vengono annullate. Un nome memorizzato sconosciuto o un formato di argomento non valido causa l'errore API anziché restituire 0. Distinguerlo da un oggetto mancante serial valido: per questo l'operazione restituisce 0.

```csharp
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

Esito del comando esterno: Integer: 1 se la sorgente non era vuota e poteva essere inviata una richiesta di trasferimento per ogni voce diretta selezionata; 0 su origine vuota, annullamento dell'ambito, destinazione non valida, timeout di caricamento o errore di invio parziale/totale. Questo è il risultato delle richieste del client, non una garanzia di svuotamento confermato dal server.


## Esempi

### Seleziona una cassa o un cadavere con la vista e trasferiscilo nello zaino

```vb
# Seleziona una cassa o un cadavere con la vista e trasferiscilo nello zaino
#
# Trasferisce tutto il contenuto diretto di una cassa, una borsa o un cadavere nel contenitore
# specificato. Il primo parametro è sempre il ritardo in millisecondi. Se non viene specificata
# alcuna origine, viene visualizzato un ambito locale: selezionare il contenitore di origine. La
# destinazione predefinita è lo zaino del personaggio attuale.
#
# Integer: 1 se la sorgente non era vuota e poteva essere inviata una richiesta di trasferimento
# per ciascuna voce diretta selezionata; 0 su origine vuota, annullamento dell'ambito,
# destinazione non valida, timeout di caricamento o errore di invio parziale/totale. Questo è il
# risultato delle richieste del client, non una garanzia di svuotamento confermato dal server.

# L'unico parametro delay=350 imposta l'intervallo 350 ms. Manca source, quindi appare il
# mirino.
# Manca anche destination: il contenuto va nello zaino del personaggio. Scegli il
# contenitore/cadavere stesso, non solo un oggetto al suo interno.
# sent riceve 1 o 0. Il significato di 0 unisce cancellazione, vuoto e fallimento; Vedi anche la
# rivista per i dettagli.

SUB LootSelected()
    UO.Print('Select a chest or corpse')
    VAR sent = UO.EmptyContainer(350)
    IF sent == 0 THEN
        UO.Print('Cancelled, empty, unavailable, or a transfer failed')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'unico parametro delay=350 imposta l'intervallo 350 ms. Manca source, quindi appare il mirino.
- Manca anche destination: il contenuto va nello zaino del personaggio. Scegli il contenitore/cadavere stesso, non solo un oggetto al suo interno.
- sent riceve 1 o 0. Il significato di 0 unisce cancellazione, vuoto e fallimento; Vedi anche la rivista per i dettagli.

### Da un famoso baule a uno zaino senza mirino

```vb
# Da un famoso baule a uno zaino senza mirino
#
# Trasferisce tutto il contenuto diretto di una cassa, una borsa o un cadavere nel contenitore
# specificato. Il primo parametro è sempre il ritardo in millisecondi. Se non viene specificata
# alcuna origine, viene visualizzato un ambito locale: selezionare il contenitore di origine. La
# destinazione predefinita è lo zaino del personaggio attuale.
#
# Integer: 1 se la sorgente non era vuota e poteva essere inviata una richiesta di trasferimento
# per ciascuna voce diretta selezionata; 0 su origine vuota, annullamento dell'ambito,
# destinazione non valida, timeout di caricamento o errore di invio parziale/totale. Questo è il
# risultato delle richieste del client, non una garanzia di svuotamento confermato dal server.

# delay=350; source è il vero serial del baule, sostituisci lo ID approssimativo con il tuo. La
# vista non appare.
# Il terzo parametro non è specificato, quindi destination=backpack. Tutti i tipi di articoli
# diretti e pile complete sono inclusi nel riporto.
# Print visualizza il risultato dell'invio da parte del client, non il numero di elementi o la
# conferma del server.

SUB EmptyKnownChest()
    VAR source = '0x40001234'
    VAR sent = UO.EmptyContainer(350, source)
    UO.Print('Client request result: ' + STR(sent))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- delay=350; source è il vero serial del baule, sostituisci lo ID approssimativo con il tuo. La vista non appare.
- Il terzo parametro non è specificato, quindi destination=backpack. Tutti i tipi di articoli diretti e pile complete sono inclusi nel riporto.
- Print visualizza il risultato dell'invio da parte del client, non il numero di elementi o la conferma del server.

### Tra due contenitori selezionati

```vb
# Tra due contenitori selezionati
#
# Trasferisce tutto il contenuto diretto di una cassa, una borsa o un cadavere nel contenitore
# specificato. Il primo parametro è sempre il ritardo in millisecondi. Se non viene specificata
# alcuna origine, viene visualizzato un ambito locale: selezionare il contenitore di origine. La
# destinazione predefinita è lo zaino del personaggio attuale.
#
# Integer: 1 se la sorgente non era vuota e poteva essere inviata una richiesta di trasferimento
# per ciascuna voce diretta selezionata; 0 su origine vuota, annullamento dell'ambito,
# destinazione non valida, timeout di caricamento o errore di invio parziale/totale. Questo è il
# risultato delle richieste del client, non una garanzia di svuotamento confermato dal server.

# AddObject con un parametro richiede di selezionare un oggetto e ne salva il nome. Le due
# selezioni vengono effettuate in sequenza.
# A EmptyContainer delay=350; source=source_bag; destination=destination_bag. Il terzo parametro
# specifica una borsa specifica anziché uno zaino.
# I nomi devono riferirsi a contenitori diversi. La AddObject cancellata rimuove il significato
# precedente del suo nome, quindi la vecchia borsa non viene utilizzata accidentalmente.

SUB MoveBetweenBags()
    UO.Print('Select source')
    UO.AddObject('source_bag')
    UO.Print('Select destination')
    UO.AddObject('destination_bag')
    VAR sent = UO.EmptyContainer(350, 'source_bag', 'destination_bag')
    UO.Print('Client request result: ' + STR(sent))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- AddObject con un parametro richiede di selezionare un oggetto e ne salva il nome. Le due selezioni vengono effettuate in sequenza.
- A EmptyContainer delay=350; source=source_bag; destination=destination_bag. Il terzo parametro specifica una borsa specifica anziché uno zaino.
- I nomi devono riferirsi a contenitori diversi. La AddObject cancellata rimuove il significato precedente del suo nome, quindi la vecchia borsa non viene utilizzata accidentalmente.

### Dall'ultimo contenitore aperto a un determinato forziere

```vb
# Dall'ultimo contenitore aperto a un determinato forziere
#
# Trasferisce tutto il contenuto diretto di una cassa, una borsa o un cadavere nel contenitore
# specificato. Il primo parametro è sempre il ritardo in millisecondi. Se non viene specificata
# alcuna origine, viene visualizzato un ambito locale: selezionare il contenitore di origine. La
# destinazione predefinita è lo zaino del personaggio attuale.
#
# Integer: 1 se la sorgente non era vuota e poteva essere inviata una richiesta di trasferimento
# per ciascuna voce diretta selezionata; 0 su origine vuota, annullamento dell'ambito,
# destinazione non valida, timeout di caricamento o errore di invio parziale/totale. Questo è il
# risultato delle richieste del client, non una garanzia di svuotamento confermato dal server.

# delay=500 - intervallo di mezzo secondo. source=lastcontainer è l'ultimo contenitore aperto
# dal server in questo client.
# destination - ID esplicito del petto; sostituire esempio. lastcontainer e lastobject hanno
# significati diversi: l'ultimo contenitore aperto e l'ultimo oggetto utilizzato.
# Prima di iniziare, assicurati che l'ultima fonte che hai aperto fosse quella che ti serve. Il
# carry non apre ricorsivamente i suoi bag annidati.

SUB EmptyLastOpened()
    VAR destination = '0x40005678'
    UO.EmptyContainer(500, 'lastcontainer', destination)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- delay=500 - intervallo di mezzo secondo. source=lastcontainer è l'ultimo contenitore aperto dal server in questo client.
- destination - ID esplicito del petto; sostituire esempio. lastcontainer e lastobject hanno significati diversi: l'ultimo contenitore aperto e l'ultimo oggetto utilizzato.
- Prima di iniziare, assicurati che l'ultima fonte che hai aperto fosse quella che ti serve. Il carry non apre ricorsivamente i suoi bag annidati.

### Seleziona la fonte con l'intento, specifica la destinazione in anticipo

```vb
# Seleziona la fonte con l'intento, specifica la destinazione in anticipo
#
# Trasferisce tutto il contenuto diretto di una cassa, una borsa o un cadavere nel contenitore
# specificato. Il primo parametro è sempre il ritardo in millisecondi. Se non viene specificata
# alcuna origine, viene visualizzato un ambito locale: selezionare il contenitore di origine. La
# destinazione predefinita è lo zaino del personaggio attuale.
#
# Integer: 1 se la sorgente non era vuota e poteva essere inviata una richiesta di trasferimento
# per ciascuna voce diretta selezionata; 0 su origine vuota, annullamento dell'ambito,
# destinazione non valida, timeout di caricamento o errore di invio parziale/totale. Questo è il
# risultato delle richieste del client, non una garanzia di svuotamento confermato dal server.

# delay=350; source=0 richiama specificamente la vista, pur mantenendo la capacità di passare un
# terzo parametro.
# destination=storage punta a uno scrigno salvato in precedenza. Una volta selezionata una
# fonte, il contenuto viene trasferito lì.
# Esc restituisce sent=0 senza riporto. Se storage è sconosciuto o non esiste, un altro
# contenitore non viene selezionato automaticamente.

SUB SelectSourceOnly()
    UO.AddObject('storage', '0x40005678')
    VAR sent = UO.EmptyContainer(350, 0, 'storage')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- delay=350; source=0 richiama specificamente la vista, pur mantenendo la capacità di passare un terzo parametro.
- destination=storage punta a uno scrigno salvato in precedenza. Una volta selezionata una fonte, il contenuto viene trasferito lì.
- Esc restituisce sent=0 senza riporto. Se storage è sconosciuto o non esiste, un altro contenitore non viene selezionato automaticamente.

---

[ru](API-UO-EmptyContainer) · [en](API-UO-EmptyContainer-en) · [uk](API-UO-EmptyContainer-uk) · [de](API-UO-EmptyContainer-de) · [fr](API-UO-EmptyContainer-fr) · [it](API-UO-EmptyContainer-it) · [es](API-UO-EmptyContainer-es) · [zh-tw](API-UO-EmptyContainer-zh-tw) · [ja](API-UO-EmptyContainer-ja) · [ko](API-UO-EmptyContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
