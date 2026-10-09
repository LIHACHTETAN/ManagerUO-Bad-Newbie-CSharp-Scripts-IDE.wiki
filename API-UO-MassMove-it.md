# UO.MassMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Abilita un trasferimento di massa una tantum di elementi del tipo selezionato. Dopo Activate MassMove, trascina un oggetto adatto con il mouse: da esso viene determinato il contenitore di origine. Altri articoli di questo tipo provenienti dalla stessa fonte seguono automaticamente. Il terzo parametro è TYPE/Graphic, non ID dell'articolo. Tutti i moduli prevedono l'attesa del primo bonifico manuale; la destinazione esplicita specifica dove andrà.

## Sintassi esatta

```text
UO.MassMove() -> Unit
UO.MassMove(delay:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

## Parametri

- `delay` — Il primo parametro è il ritardo tra le richieste di trasferimento in millisecondi, un numero intero da 0 a 2147483647. 350 significa 0,35 secondi. Con 0, non viene inviato più di un trasferimento successivo per frame di gioco. Nessun ritardo viene aggiunto a GrabDelay. Un valore negativo disabilita la modalità e cancella la coda; per lo spegnimento è preferibile la notazione in chiaro UO.MassMove().
- `quantity` — Il secondo parametro è il limite TOTALE dei singoli elementi dell'oggetto (items), compreso il primo trasferimento manuale. Una pila/pila conta come uno item, indipendentemente dalla quantità al suo interno. 50 significa fino a 50 pile intere o 50 singoli articoli. Lo stack NON viene diviso a questo limite. 0 o nessun parametro: tutto adatto items. Non sono ammessi valori negativi.
- `type` — Il terzo parametro è il codice del tipo di articolo (Graphic/Type), un numero intero 0..65535, ad esempio 0x0EED o la stringa "0x0EED" per l'oro. Questo NON è serial/ID e NON il nome AddObject. 0 o assenza determina la tipologia mediante il primo trasferimento manuale. Con un tipo esplicito, il trascinamento di un altro tipo non attiva la coda; La modalità continua ad attendere un elemento adatto.
- `destination` — Il quarto parametro è la destinazione. Il baule Serial (numero/stringa hex) o il nome salvato AddObject seleziona un contenitore; X/Y - un posto dentro la sua finestra. backpack, self e my selezionano lo zaino del personaggio attuale, anche con le coordinate all'interno dello zaino. ground o 0 seleziona il terreno: X/Y/Z - posizione assoluta sulla mappa, sono richiesti tutti e tre i parametri. lastcontainer - ultimo contenitore aperto; lastobject, lasttarget, lastcorpse, finditem, laststatus sono validi se puntano ad un contenitore disponibile. receiving e catchbag selezionano il contenitore SetCatchBag installato e, se non è installato, lo zaino. self/my qui significa esattamente lo zaino, anche se GetX(self) legge la posizione del personaggio. I nomi vengono confrontati senza distinzione tra maiuscole e minuscole; un nome sconosciuto o non ancora impostato dà errore anziché far cadere l'oggetto a terra. Senza destination, la posizione viene ricordata dal primo reset manuale: è possibile posizionare il campione sia all'interno del contenitore che a terra. Per la terra si ricorda il mondo X/Y/Z del primo reset.
- `x` — Quinto parametro. Per un contenitore, le coordinate all'interno del contenitore; -1 o 65535 significa posizionamento automatico. Per il suolo: le coordinate assolute della mappa, da 0 a 65535. Per un modulo senza X/Y/Z, -1 viene utilizzato nel contenitore esplicito.
- `y` — Sesto parametro. Per un contenitore: le coordinate all'interno del contenitore, -1/65535 per il posizionamento automatico; per il terreno - la coordinata assoluta della mappa 0..65535. Per un modulo senza coordinate in un contenitore esplicito, viene utilizzato -1.
- `z` — Il settimo parametro è l'altezza di destinazione, intero -128..127. Il contenitore solitamente contiene 0; a terra indicano l'altezza effettiva. Nella forma abbreviata, l'altezza e X/Y vengono presi dal trasferimento manuale.

## Restituisce

Unit: nessun valore. Activate MassMove significa abilitare l'attesa di trasferimento manuale. La riga totale riporta il numero dei singoli items per i quali sono state inviate le richieste, compresa la prima. Lo stack è considerato uno item; il risultato non conferma l'accettazione di ciascuna richiesta da parte del server.

## Comportamento

- Moduli registrati con argomenti 0, 1, 2, 3, 4 e 7. X/Y/Z possono essere specificati solo insieme. I moduli con argomenti 5, 6 o 8 non sono supportati. Ordine: delay, quantity, type, destination, x, y, z.
- UO.MassMove(350, 0) e il comando della console massmove 350 0 abilitano la modalità. Con il prefisso client standard nella chat di gioco, inserisci ,massmove 350 0. È possibile assegnare un comando ad un tasto attraverso l'azione della macro Basic Command.
- Attiva la modalità di acquisizione PRIMA del mouse. Il primo trasferimento manuale conta come uno item: l'intero stack di 1000 viene trasferito e consuma solo uno spazio dal limite 50. La modalità abilitata accetta stack completi senza una finestra di dialogo divisa. Se parte della pila è stata prelevata prima dell'inclusione, il trasferimento viene rifiutato: rimettere a posto la parte e ricominciare.
- Un'attivazione si riferisce ad un trasferimento manuale. Dopo aver selezionato un campione, la modalità di selezione si disattiva; la coda rimanente viene elaborata automaticamente. La semplice chiamata di MoveItem da un altro script non conta come selezione manuale del campione.
- Viene confrontato il tipo Graphic. Il colore non viene filtrato in questo comando. Vengono elaborati solo i contenuti diretti del contenitore di origine; Le buste incluse non si aprono. I nuovi elementi visualizzati dopo la creazione della coda non vengono aggiunti ad essa. Se il campione giaceva a terra, vengono presi in considerazione gli oggetti caricati dello stesso tipo nel raggio di cattura.
- La quantità è il limite massimo delle richieste. Il comando non ritenta automaticamente i trasferimenti rifiutati dal server. Se il server fallisce, la destinazione non è disponibile, il personaggio muore o non è possibile prendere l'oggetto successivo, l'operazione viene interrotta. Quando il cursore è occupato, la coda attende fino a 5 secondi per liberarsi.
- UO.MassMove() disattiva la modalità e annulla la coda rimanente. Anche UO.TerminateAll() e l'uscita dal carattere lo annullano. Una richiesta già inviata non viene annullata mediante annullamento. La coda viene eseguita dal client dopo la restituzione del comando; la riga successiva dello script non significa che il server abbia già completato il trasferimento.
- Per eseguire la migrazione completa di diversi tipi di contenuto, utilizzare EmptyContainer. Per trasferire un articolo specifico: MoveItem. Gli otto argomenti source, type, color, destination, x, y, z, delay si riferiscono a MoveItems, non a MassMove.
- Chiamando correttamente più volte lo stesso comando, mentre la modalità è ancora in attesa del primo trascinamento del mouse, si disattiva l'attesa: Deactivate MassMove/MassPriceMove appare direttamente nella finestra di gioco. La chiamata successiva riattiva la modalità. Dopo il primo trasferimento, utilizza il modulo senza argomenti per interrompere la coda rimanente. Le richieste già inviate non vengono annullate.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Abilita un trasferimento di massa una tantum di elementi del tipo selezionato. Dopo Activate MassMove, trascina un oggetto adatto con il mouse: da esso viene determinato il contenitore di origine. Altri articoli di questo tipo provenienti dalla stessa fonte seguono automaticamente. Il terzo parametro è TYPE/Graphic, non ID dell'articolo. Tutti i moduli prevedono l'attesa del primo bonifico manuale; la destinazione esplicita specifica dove andrà.

Moduli registrati:
```text
UO.MassMove() -> Unit
UO.MassMove(delay:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

Moduli registrati con argomenti 0, 1, 2, 3, 4 e 7. X/Y/Z possono essere specificati solo insieme. I moduli con argomenti 5, 6 o 8 non sono supportati. Ordine: delay, quantity, type, destination, x, y, z.

Frammento testato C#:
```csharp
case "massmove":
                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);
                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),
                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,
                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,
                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,
                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,
                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,
                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);
                    break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. MassMove

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

UO.MassMove(350, 0) e il comando della console massmove 350 0 abilitano la modalità. Con il prefisso client standard nella chat di gioco, inserisci ,massmove 350 0. È possibile assegnare un comando ad un tasto tramite la macro azione Basic Command.

Frammento testato C#:
```csharp
public void MassMove(int delayMs, int quantity, int type, int destination, int x, int y, int z)
            => Invoke(() => _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `MassMove`.

Unit: nessun valore. Activate MassMove significa abilitare l'attesa di trasferimento manuale. La riga totale riporta il numero dei singoli items per i quali sono state inviate le richieste, compresa la prima. Lo stack è considerato uno item; il risultato non conferma l'accettazione di ciascuna richiesta da parte del server.


## Esempi

### Abilita il trascinamento del mouse senza limiti

```vb
# Abilita il trascinamento del mouse senza limiti
#
# Abilita un trasferimento di massa una tantum di elementi del tipo selezionato. Dopo Activate MassMove
# trascinare con il mouse un oggetto adatto: da esso si determina il contenitore iniziale. Il resto
# gli elementi di questo tipo provenienti dalla stessa fonte seguono automaticamente. Terzo parametro -
# Articolo TYPE/Graphic, non ID. Tutti i moduli prevedono l'attesa del primo bonifico manuale; esplicito
# la destinazione determina dove andrà.
#
# Unit: nessun valore. Activate MassMove significa abilitare l'attesa di trasferimento manuale. Finale
# La riga riporta il numero dei singoli items per i quali sono state inviate le richieste, compresa la prima. Pila
# conta come uno item; il risultato non conferma l'accettazione di ciascuna richiesta da parte del server.

# delay=350: le seguenti richieste sono separate da almeno 350 ms. quantity=0: personalizzazione superiore
# non c'è limite.
# type, destination e X/Y/Z non vengono trasmessi. Dopo Activate MassMove trascinare il campione dal sacchetto a
# petto: tipo e fonte vengono presi da esso, destinazione - dalla posizione dello scarico.
# Se il campione è oro, vengono spostate le pile d'oro caricate dello stesso contenitore originale.
# Rimangono elementi di altro tipo. Print spiega solo la successiva azione manuale.

SUB SortGold()
    UO.MassMove(350, 0)
    UO.Print('Drag one sample item to the destination container')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- delay=350: le seguenti richieste sono separate da almeno 350 ms. quantity=0: non esiste un limite utente superiore.
- type, destination e X/Y/Z non vengono trasmessi. Dopo Activate MassMove, trascina il campione dalla borsa al baule: il tipo e la fonte vengono presi da esso, la destinazione è dal luogo di rilascio.
- Se il campione è oro, vengono spostate le pile d'oro caricate dello stesso contenitore originale. Rimangono elementi di altro tipo. Print spiega solo la successiva azione manuale.

### Sposta 50 intere pile da 100

```vb
# Sposta 50 intere pile da 100
#
# Abilita un trasferimento di massa una tantum di elementi del tipo selezionato. Dopo Activate MassMove
# trascinare con il mouse un oggetto adatto: da esso si determina il contenitore iniziale. Il resto
# gli elementi di questo tipo provenienti dalla stessa fonte seguono automaticamente. Terzo parametro -
# Articolo TYPE/Graphic, non ID. Tutti i moduli prevedono l'attesa del primo bonifico manuale; esplicito
# la destinazione determina dove andrà.
#
# Unit: nessun valore. Activate MassMove significa abilitare l'attesa di trasferimento manuale. Finale
# La riga riporta il numero dei singoli items per i quali sono state inviate le richieste, compresa la prima. Pila
# conta come uno item; il risultato non conferma l'accettazione di ciascuna richiesta da parte del server.

# delay imposta 350 ms. total viene passato al secondo parametro quantity e limita l'INTERA operazione
# 50 separato items.
# Se la sorgente contiene stack 100 dello stesso tipo, verranno trasferiti tutti gli stack 50: il primo
# manuale e anche 49. Ogni pila può contenere un importo diverso; non influenza il contatore. Se
# Questi sono articoli singoli, vengono trasportati articoli singoli 50.
# Non ci sono altre opzioni: la prima cattura e assegnazione vengono selezionate con il mouse dopo la chiamata.

SUB MoveFifty()
    VAR delay = 350
    VAR total = 50
    UO.MassMove(delay, total)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- delay imposta 350 ms. total viene passato al secondo parametro quantity e limita l'INTERA operazione di 50 al singolo items.
- Se la sorgente contiene stack 100 dello stesso tipo, verranno trasferiti tutti gli stack 50: il primo manuale e un altro 49. Ogni pila può contenere un importo diverso; non influenza il contatore. Se si tratta di articoli singoli, vengono trasferiti gli articoli singoli 50.
- Non ci sono altre opzioni: la prima cattura e assegnazione vengono selezionate con il mouse dopo la chiamata.

### Seleziona il tipo di oro e imposta il forziere in anticipo

```vb
# Seleziona il tipo di oro e imposta il forziere in anticipo
#
# Abilita un trasferimento di massa una tantum di elementi del tipo selezionato. Dopo Activate MassMove
# trascinare con il mouse un oggetto adatto: da esso si determina il contenitore iniziale. Il resto
# gli elementi di questo tipo provenienti dalla stessa fonte seguono automaticamente. Terzo parametro -
# Articolo TYPE/Graphic, non ID. Tutti i moduli prevedono l'attesa del primo bonifico manuale; esplicito
# la destinazione determina dove andrà.
#
# Unit: nessun valore. Activate MassMove significa abilitare l'attesa di trasferimento manuale. Finale
# La riga riporta il numero dei singoli items per i quali sono state inviate le richieste, compresa la prima. Pila
# conta come uno item; il risultato non conferma l'accettazione di ciascuna richiesta da parte del server.

# goldType - TYPE oro, non ID uno stack separato. AddObject salva il baule serial in chest;
# sostituisci 0x40005678 con il tuo ID.
# delay=350 ms, quantity=50 individuale items, type=0x0EED, destination=chest. Il limite comprende
# il primo stack e non più 49; il tutto.
# x=-1 e y=-1 impostano il posizionamento automatico nel petto, z=0. Questi sono tutti e sette i parametri.
# La coda inizierà dopo aver trascinato manualmente l'oro. La sua borsa originale diventerà la fonte.
# Uno chest esplicito sostituisce la posizione di ripristino del mouse; un elemento di altro tipo non avvia la coda.

SUB MoveGoldToChest()
    VAR goldType = '0x0EED'
    UO.AddObject('chest', '0x40005678')
    UO.MassMove(350, 50, goldType, 'chest', -1, -1, 0)
    UO.Print('Now drag one gold stack from the source bag')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- goldType - TYPE oro, non ID uno stack separato. AddObject salva il baule serial in chest; sostituisci 0x40005678 con il tuo ID.
- delay=350 ms, quantity=50 individuale items, type=0x0EED, destination=chest. Il limite comprende il primo stack e non più di 49; il tutto.
- x=-1 e y=-1 impostano il posizionamento automatico nel petto, z=0. Questi sono tutti e sette i parametri.
- La coda inizierà dopo aver trascinato manualmente l'oro. La sua borsa originale diventerà la fonte. Uno chest esplicito sostituisce la posizione di ripristino del mouse; un elemento di altro tipo non avvia la coda.

### Seleziona un campione con il mouse, ma prepara il terreno in anticipo

```vb
# Seleziona un campione con il mouse, ma prepara il terreno in anticipo
#
# Abilita un trasferimento di massa una tantum di elementi del tipo selezionato. Dopo Activate MassMove
# trascinare con il mouse un oggetto adatto: da esso si determina il contenitore iniziale. Il resto
# gli elementi di questo tipo provenienti dalla stessa fonte seguono automaticamente. Terzo parametro -
# Articolo TYPE/Graphic, non ID. Tutti i moduli prevedono l'attesa del primo bonifico manuale; esplicito
# la destinazione determina dove andrà.
#
# Unit: nessun valore. Activate MassMove significa abilitare l'attesa di trasferimento manuale. Finale
# La riga riporta il numero dei singoli items per i quali sono state inviate le richieste, compresa la prima. Pila
# conta come uno item; il risultato non conferma l'accettazione di ciascuna richiesta da parte del server.

# delay=350 ms, quantity=0 - tutti adatti items. type=0 prende il tipo dal futuro manuale
# trasferimento.
# destination=0 significa terra, quindi è indicata la tripla completa x,y,z. GetX/GetY/GetZ qui
# restituisce la posizione attuale del personaggio.
# Dopo aver chiamato, prendi e rilascia il campione con il mouse. La squadra invierà lui e gli altri idonei
# items alle coordinate specificate, anche se il mouse era sopra il contenitore. Controlli del server
# disponibilità di terreno.

SUB MoveToGround()
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    UO.MassMove(350, 0, 0, 0, x, y, z)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- delay=350 ms, quantity=0 - tutti adatti items. type=0 prende il tipo dal futuro trasferimento manuale.
- destination=0 significa terra, quindi è indicata la tripla completa x,y,z. GetX/GetY/GetZ qui restituisce la posizione corrente del carattere.
- Dopo aver chiamato, prendi e rilascia il campione con il mouse. Il comando lo invierà e altri items corrispondenti alle coordinate specificate, anche se il mouse era sopra il contenitore. Il server controlla la disponibilità del terreno.

### Trasporta fino a dieci oggetti di un tipo conosciuto in uno zaino

```vb
# Trasporta fino a dieci oggetti di un tipo conosciuto in uno zaino
#
# Abilita un trasferimento di massa una tantum di elementi del tipo selezionato. Dopo Activate MassMove
# trascinare con il mouse un oggetto adatto: da esso si determina il contenitore iniziale. Il resto
# gli elementi di questo tipo provenienti dalla stessa fonte seguono automaticamente. Terzo parametro -
# Articolo TYPE/Graphic, non ID. Tutti i moduli prevedono l'attesa del primo bonifico manuale; esplicito
# la destinazione determina dove andrà.
#
# Unit: nessun valore. Activate MassMove significa abilitare l'attesa di trasferimento manuale. Finale
# La riga riporta il numero dei singoli items per i quali sono state inviate le richieste, compresa la prima. Pila
# conta come uno item; il risultato non conferma l'accettazione di ciascuna richiesta da parte del server.

# delay=500 - mezzo secondo; quantity=10 - dieci singoli oggetti/pile per l'intera operazione.
# type=0x0F7A - tipologia grafica dell'articolo. Per favore indica la tua tipologia; numero di serie della specie 0x40001234 qui
# inaccettabile.
# destination=backpack — zaino del personaggio. Le coordinate non vengono trasmesse, quindi al suo interno
# Vengono utilizzati x=-1, y=-1, z=0.
# La fonte viene selezionata trasferendo prima manualmente un elemento adatto. Se la fonte è già uno zaino,
# scegli una borsa di origine diversa per un trasporto utile.

SUB MoveTenToBackpack()
    UO.MassMove(500, 10, '0x0F7A', 'backpack')
    UO.Print('Drag one matching item from the source chest')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- delay=500 - mezzo secondo; quantity=10 - dieci singoli oggetti/pile per l'intera operazione.
- type=0x0F7A - tipologia grafica dell'articolo. Per favore indica la tua tipologia; Il numero di serie del modulo 0x40001234 non è consentito qui.
- destination=backpack — zaino del personaggio. Le coordinate non vengono trasmesse, quindi al suo interno vengono utilizzate x=-1, y=-1, z=0.
- La fonte viene selezionata trasferendo prima manualmente un elemento adatto. Se la fonte è già uno zaino, scegli una borsa diversa per un trasporto utile.

### Interrompi il trasferimento rimanente

```text
UO.MassMove()
```

**Spiegazione dei parametri e dell’esecuzione:**

- Nessun argomento: questo modulo è appositamente progettato per disattivare la modalità e annullare la coda.
- Assegnare una stringa a un tasto separato tramite Basic Command. Per interrompere altre procedure contemporaneamente, utilizzare UO.TerminateAll().
- Le richieste già inviate al server non vengono richiamate. La modalità interrotta non si riavvia automaticamente dopo il successivo trascinamento manuale.

### Seleziona un posto all'interno del baule in base a un oggetto già presente lì

```vb
# Seleziona un posto all'interno del baule in base a un oggetto già presente lì
#
# Abilita un trasferimento di massa una tantum di elementi del tipo selezionato. Dopo Activate MassMove
# trascinare con il mouse un oggetto adatto: da esso si determina il contenitore iniziale. Il resto
# gli elementi di questo tipo provenienti dalla stessa fonte seguono automaticamente. Terzo parametro -
# Articolo TYPE/Graphic, non ID. Tutti i moduli prevedono l'attesa del primo bonifico manuale; esplicito
# la destinazione determina dove andrà.
#
# Unit: nessun valore. Activate MassMove significa abilitare l'attesa di trasferimento manuale. Finale
# La riga riporta il numero dei singoli items per i quali sono state inviate le richieste, compresa la prima. Pila
# conta come uno item; il risultato non conferma l'accettazione di ciascuna richiesta da parte del server.

# Innanzitutto, posiziona manualmente l'oggetto nella posizione desiderata nel baule. Il primo AddObject sceglie il baule stesso
# e lo salva ID in chest. Il secondo seleziona l'oggetto al suo interno e memorizza ID
# position_sample.
# GetX/GetY per un articolo all'interno di un contenitore restituisce le sue coordinate all'interno di quel contenitore.
# Non dipendono da dove si trova la finestra del torace sullo schermo.
# delay=350 ms, quantity=50 intero items, type=0 è determinato dal futuro trasferimento manuale da
# sorgente, destination=chest.
# x e y impostano la posizione selezionata all'interno del baule, quest'ultimo z=0. L'articolo position_sample serve
# coordinate di sola lettura; la provenienza e la tipologia trasportata sono determinate dal successivo manuale
# trasferimento.
# Per uno zaino, sostituire chest con backpack o self. Per uso terrestre ground e coordinate
# carte, ad esempio UO.GetX(), UO.GetY(), UO.GetZ() senza argomenti per la posizione corrente del carattere.

SUB CopyContainerPosition()
    UO.Print('Select the destination chest')
    UO.AddObject('chest')
    UO.Print('Select an item already at the desired position inside that chest')
    UO.AddObject('position_sample')
    VAR x = UO.GetX('position_sample')
    VAR y = UO.GetY('position_sample')
    UO.MassMove(350, 50, 0, 'chest', x, y, 0)
    UO.Print('Drag one source item to start the transfer')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Innanzitutto, posiziona manualmente l'oggetto nella posizione desiderata nel baule. Il primo AddObject seleziona il baule stesso e lo memorizza ID in chest. Il secondo seleziona l'oggetto al suo interno e memorizza ID in position_sample.
- GetX/GetY per un articolo all'interno di un contenitore restituisce le sue coordinate all'interno di quel contenitore. Non dipendono da dove si trova la finestra del torace sullo schermo.
- delay=350 ms, quantity=50 intero items, type=0 è determinato dal futuro trasferimento manuale dalla sorgente, destination=chest.
- x e y impostano la posizione selezionata all'interno del baule, quest'ultimo z=0. L'articolo position_sample viene utilizzato solo per la lettura delle coordinate; l'origine e il tipo da migrare vengono determinati dalla successiva migrazione manuale.
- Per uno zaino, sostituire chest con backpack o self. Per il territorio usa ground e coordinate della mappa come UO.GetX(), UO.GetY(), UO.GetZ() senza argomenti per la posizione attuale del personaggio.

### Dal petto a terra: seleziona la posizione con il mouse

```vb
# Dal petto a terra: seleziona la posizione con il mouse
#
# Abilita un trasferimento di massa una tantum di elementi del tipo selezionato. Dopo Activate MassMove
# trascinare con il mouse un oggetto adatto: da esso si determina il contenitore iniziale. Il resto
# gli elementi di questo tipo provenienti dalla stessa fonte seguono automaticamente. Terzo parametro -
# Articolo TYPE/Graphic, non ID. Tutti i moduli prevedono l'attesa del primo bonifico manuale; esplicito
# la destinazione determina dove andrà.
#
# Unit: nessun valore. Activate MassMove significa abilitare l'attesa di trasferimento manuale. Finale
# La riga riporta il numero dei singoli items per i quali sono state inviate le richieste, compresa la prima. Pila
# conta come uno item; il risultato non conferma l'accettazione di ciascuna richiesta da parte del server.

# delay=350 - almeno 350 ms tra le richieste successive. quantity=50 - fino a 50 individuale
# items/pile intere, compreso il campione; queste non sono unità 50 da uno stack.
# Dopo Activate MassMove, prendi l'oggetto nella cassa aperta e posizionalo a terra con il mouse. Il suo tipo
# e il baule originale sono determinati dal campione; le destinazioni del mondo X/Y/Z vengono ricordate localmente
# questo ripristino.
# I rimanenti oggetti caricati dello stesso tipo da questo baule verranno inviati allo stesso punto
# terra. Il contenuto dei sacchetti annidati e di altri tipi non viene influenzato. Per tutti gli items adatti
# Invece di 50, inserisci 0.
# MassMove non ha alcun valore restituito. La procedura termina dopo aver attivato la modalità, gira
# continua a funzionare nel client. Il messaggio finale conta le richieste inviate, non
# conferma del server. Per cancellare la coda rimanente, chiamare UO.MassMove().

SUB ChestToGroundByMouse()
    ' Arm the mode before picking up the first item.
    UO.MassMove(350, 50)
    ' Drag one stack from the chest onto a nearby world tile.
    UO.Print('Drag one item from the chest onto the ground')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- delay=350 - almeno 350 ms tra le richieste successive. quantity=50 - fino a 50 singoli items/stalle intere, incluso un campione; queste non sono unità 50 da uno stack.
- Dopo Activate MassMove, prendi l'oggetto nella cassa aperta e posizionalo a terra con il mouse. Il suo tipo e la cassa originale sono determinati dal modello; le destinazioni del mondo X/Y/Z vengono ricordate nella posizione di questo ripristino.
- I restanti oggetti dello stesso tipo caricati da questo baule vengono inviati allo stesso punto a terra. Il contenuto dei sacchetti annidati e di altri tipi non viene influenzato. Per tutti i items applicabili, sostituire 50 con 0.
- MassMove non ha alcun valore restituito. La procedura termina dopo l'attivazione della modalità, la coda continua a funzionare nel client. Il messaggio finale conta le richieste inviate, non le conferme del server. Per cancellare la coda rimanente, chiamare UO.MassMove().

---

[ru](API-UO-MassMove) · [en](API-UO-MassMove-en) · [uk](API-UO-MassMove-uk) · [de](API-UO-MassMove-de) · [fr](API-UO-MassMove-fr) · [it](API-UO-MassMove-it) · [es](API-UO-MassMove-es) · [zh-tw](API-UO-MassMove-zh-tw) · [ja](API-UO-MassMove-ja) · [ko](API-UO-MassMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
