[Українська](API-UO-MassMove) · [Русский](RU-API-UO-MassMove) · [English](EN-API-UO-MassMove) · [Deutsch](DE-API-UO-MassMove) · [Français](FR-API-UO-MassMove) · [Italiano](IT-API-UO-MassMove) · [Español](ES-API-UO-MassMove) · [繁體中文](ZH-TW-API-UO-MassMove) · [日本語](JA-API-UO-MassMove) · [한국어](KO-API-UO-MassMove)

# UO.MassMove

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.MassMove();
void UO.MassMove(object? arg0);
void UO.MassMove(object? arg0, object? arg1);
void UO.MassMove(object? arg0, object? arg1, object? arg2);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MassMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Abilita un trasferimento di massa una tantum di elementi del tipo selezionato. Dopo l'attivazione MassMove trascinare con il mouse un elemento adatto: da questo viene determinato il contenitore di origine. Altri articoli di questo tipo provenienti dalla stessa fonte seguono automaticamente. Il terzo parametro è TYPE/Grafica, non ID dell'elemento. Tutti i moduli prevedono l'attesa del primo bonifico manuale; la destinazione esplicita specifica dove andrà.

## Parametri

- `delay` — Il primo parametro è il ritardo tra le richieste di trasferimento in millisecondi, un numero intero da 0 a 2147483647. 350 significa 0,35 secondi. Con 0 non viene inviato più di un carry successivo per frame di gioco. Nessun ritardo viene aggiunto a GrabDelay. Un valore negativo disabilita la modalità e cancella la coda; per lo spegnimento è preferibile una chiara notazione UO.MassMove().
- `quantity` - Il secondo parametro è il limite TOTALE dei singoli articoli (articoli), compreso il primo trasferimento manuale. Una pila/pila è considerata un articolo, indipendentemente dalla quantità contenuta. 50 significa fino a 50 pile intere o 50 singoli elementi. Lo stack NON viene diviso a questo limite. 0 o nessun parametro: tutti gli elementi adatti. Non sono ammessi valori negativi.
- `type` - Il terzo parametro è il codice del tipo di oggetto (Grafico/Tipo), il numero intero 0..65535, ad esempio 0x0EED o la stringa "0x0EED" per l'oro. Questo NON è serial/ID e NON il nome AddObject. 0 o assenza determina la tipologia dal primo trasferimento manuale. Con un tipo esplicito, il trascinamento di un altro tipo non attiva la coda; La modalità continua ad attendere un elemento adatto.
- `destination` — Il quarto parametro è lo scopo. Seriale del baule (numero/stringa esadecimale) o nome memorizzato AddObject seleziona il contenitore; X/Y è un posto all'interno della sua finestra. backpack, self e my seleziona lo zaino del personaggio attuale, anche con le coordinate all'interno dello zaino. ground o 0 seleziona il terreno: X/Y/Z - posizione assoluta sulla mappa, sono richiesti tutti e tre i parametri. lastcontainer — ultimo contenitore aperto; lastobject, lasttarget, lastcorpse, finditem, laststatus sono validi se puntano a un contenitore disponibile. receiving e catchbag seleziona il contenitore SetCatchBag installato e, se non è installato, lo zaino. self/my qui significa lo zaino, anche se GetX(self) legge la posizione del personaggio. I nomi vengono confrontati senza distinzione tra maiuscole e minuscole; un nome sconosciuto o non ancora impostato dà errore anziché far cadere l'oggetto a terra. Senza destinazione, la posizione viene ricordata dal primo reset manuale: è possibile posizionare il campione sia all'interno del contenitore che a terra. Per la terra viene ricordato il mondo X/Y/Z del primo reset.
- `x` — Quinto parametro. Per un contenitore, le coordinate all'interno del contenitore; -1 o 65535 significa posizionamento automatico. Per la terra, la coordinata assoluta della mappa, da 0 a 65535. Per una forma senza X/Y/Z, -1 viene utilizzato in un contenitore esplicito.
- `y` — Sesto parametro. Per un contenitore: le coordinate all'interno del contenitore, -1/65535 per il posizionamento automatico; per il suolo - la coordinata assoluta della mappa 0..65535. Per un modulo senza coordinate in un contenitore esplicito, utilizzare -1.
- `z` — Il settimo parametro è l'altezza di destinazione, intero -128..127. Il contenitore solitamente contiene 0; a terra indicano l'altezza effettiva. Nella forma abbreviata, l'altezza e X/Y vengono ricavate dal trasferimento manuale.

## Valore restituito

void: nessun valore. Attivare MassMove significa abilitare l'attesa del trasferimento manuale. La riga del totale riporta il numero dei singoli articoli per i quali sono state inviate le richieste, compreso il primo. Una pila è considerata un elemento; il risultato non conferma l'accettazione di ciascuna richiesta da parte del server.

## Comportamento

- Vengono registrati i moduli con argomenti 0, 1, 2, 3, 4 e 7. X/Y/Z sono specificati solo insieme. I moduli con argomenti 5, 6 o 8 non sono supportati. Ordine: ritardo, quantità, type, destinazione, x, y, z.
- Attiva la modalità di acquisizione PRIMA del mouse. Il primo trasferimento manuale è considerato un elemento: lo stack da 1000 viene trasferito interamente e consuma solo uno spazio dal limite 50. La modalità abilitata accetta stack completi senza una finestra di dialogo divisa. Se parte della pila è stata prelevata prima dell'inclusione, il trasferimento viene rifiutato: rimettere a posto la parte e ricominciare.
- Un'attivazione si riferisce ad un trasferimento manuale. Dopo aver selezionato un campione, la modalità di selezione si disattiva; la coda rimanente viene elaborata automaticamente. Una normale chiamata a MoveItem da un altro script non conta come selezione manuale del campione.
- Viene confrontato il tipo Grafico. Il colore non viene filtrato in questo comando. Vengono elaborati solo i contenuti diretti del contenitore di origine; Le buste incluse non si aprono. I nuovi elementi visualizzati dopo la creazione della coda non vengono aggiunti ad essa. Se il campione giaceva a terra, vengono presi in considerazione gli oggetti caricati dello stesso tipo nel raggio di cattura.
- La quantità è il limite massimo delle richieste. Il comando non ritenta automaticamente i trasferimenti rifiutati dal server. Se il server fallisce, la destinazione non è disponibile, il personaggio muore o non è possibile prendere l'oggetto successivo, l'operazione viene interrotta. Quando il cursore è occupato, la coda attende fino a 5 secondi per liberarsi.
- UO.MassMove() disattiva la modalità e annulla la coda rimanente. UO.TerminateAll() e lasciando il carattere lo cancellano anche. Una richiesta già inviata non viene annullata mediante annullamento. La coda viene eseguita dal client dopo la restituzione del comando; la riga successiva dello script non significa che il server abbia già completato il trasferimento.
- Per migrare completamente diversi tipi di contenuto, utilizzare EmptyContainer. Per trasportare un oggetto specifico - MoveItem. Gli otto argomenti source, type, color, Destination, x, y, z, delay si riferiscono a MoveItems, non a MassMove.
- Richiamare correttamente lo stesso comando ripetutamente, mentre la modalità è ancora in attesa del primo trascinamento del mouse, disattiva l'attesa: Disattiva MassMove/MassPriceMove appare direttamente nella finestra di gioco. La chiamata successiva riattiva la modalità. Dopo il primo trasferimento, utilizza il modulo senza argomenti per interrompere la coda rimanente. Le richieste già inviate non vengono annullate.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Abilita il trasferimento del mouse senza limitare il numero - script diretto

**Parametri e flusso di esecuzione:**

- ritardo=350: le richieste successive sono separate da almeno 350 ms. quantità=0: non esiste un limite utente superiore.
- type, destinazione e X/Y/Z non vengono trasmessi. Dopo l'attivazione MassMove, trascina il campione dalla borsa al baule: il tipo e la fonte vengono presi da esso, la destinazione è dal luogo di rilascio.
- Se il campione è oro, vengono spostate le pile d'oro caricate dello stesso contenitore originale. Rimangono elementi di altro tipo. Print spiega solo la successiva azione manuale.

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

### 2. Trasferisci 50 interi stack da 100 - funzione script

**Parametri e flusso di esecuzione:**

- il ritardo imposta 350 ms. il totale viene passato al secondo parametro quantità e limita l'INTERA operazione 50 ai singoli articoli.
- Se la sorgente contiene 100 stack dello stesso tipo, verranno trasferiti 50 interi stack: il primo manuale uno e l'altro 49. Ogni pila può contenere un importo diverso; non influenza il contatore. Se si tratta di elementi singoli, vengono trasferiti elementi singoli 50.
- Non ci sono altre opzioni: la prima cattura e assegnazione vengono selezionate con il mouse dopo la chiamata.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var delay = 350;
    var total = 50;
    UO.MassMove(delay, total);
    return null;
}
```

### 3. Seleziona il tipo di oro e imposta il forziere in anticipo - classe dello scenario

**Parametri e flusso di esecuzione:**

- goldType - TYPE oro, non ID uno stack separato. AddObject salva serial del forziere nel petto; sostituisci 0x40005678 con il tuo ID.
- ritardo=350 ms, quantità=50 singoli articoli, type=0x0EED, destinazione=cassa. Il limite comprende la prima pila e non più di 49; il tutto.
- x=-1 e y=-1 impostano il posizionamento automatico nel petto, z=0. Questi sono tutti e sette i parametri.
- La coda inizierà dopo aver trascinato manualmente l'oro. La sua borsa originale diventerà la fonte. Una cassa esplicita sostituisce la posizione di ripristino del mouse; un elemento di altro tipo non avvia la coda.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var goldType = "0x0EED";
        UO.AddObject("chest", "0x40005678");
        UO.MassMove(350, 50, goldType, "chest", -1, -1, 0);
        UO.Print("Now drag one gold stack from the source bag");
        return null;
    }
}
```

### 4. Seleziona un campione con il mouse, ma prepara il terreno in anticipo - script diretto

**Parametri e flusso di esecuzione:**

- ritardo=350 ms, quantità=0 — tutti gli articoli adatti. type=0 prende il tipo dal futuro trasferimento manuale.
- destinazione=0 significa terra, quindi viene data la terna intera x,y,z. GetX/GetY/GetZ qui restituisce la posizione corrente del personaggio.
- Dopo aver chiamato, prendi e rilascia il campione con il mouse. Il comando lo invierà e altri elementi corrispondenti alle coordinate specificate, anche se il mouse si trovava sopra il contenitore. Il server controlla la disponibilità del terreno.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
UO.MassMove(350, 0, 0, 0, x, y, z);
```

### 5. Sposta fino a dieci oggetti di un tipo noto in uno zaino - funzione script

**Parametri e flusso di esecuzione:**

- ritardo=500 — mezzo secondo; quantità=10 - dieci singoli articoli/pile per l'intera operazione.
- type=0x0F7A — tipo grafico dell'articolo. Per favore indica la tua tipologia; il numero di serie del modulo 0x40001234 non è consentito qui.
- destinazione=backpack — zaino del personaggio. Le coordinate non vengono trasmesse, quindi al suo interno vengono utilizzati x=-1, y=-1, z=0.
- La fonte viene selezionata trasferendo prima manualmente un elemento adatto. Se la fonte è già uno zaino, scegli una borsa diversa per un trasporto utile.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MassMove(500, 10, "0x0F7A", "backpack");
    UO.Print("Drag one matching item from the source chest");
    return null;
}
```

### 6. Seleziona un posto all'interno di una cassa in base a un oggetto già presente - classe dello scenario

**Parametri e flusso di esecuzione:**

- Innanzitutto, posiziona manualmente l'oggetto nella posizione desiderata nel baule. Il primo AddObject seleziona il baule stesso e lo memorizza ID nel baule. Il secondo seleziona l'elemento al suo interno e memorizza ID in position_sample.
- GetX/GetY per un elemento all'interno di un contenitore restituisce le sue coordinate all'interno di quel contenitore. Non dipendono da dove si trova la finestra del torace sullo schermo.
- ritardo=350 ms, quantità=50 articoli interi, type=0 determinato dal futuro trasferimento manuale dalla fonte, destinazione=petto.
- xey definiscono la posizione selezionata all'interno del baule, l'ultima z=0. L'oggetto position_sample serve solo per leggere le coordinate; l'origine e il tipo da migrare vengono determinati dalla successiva migrazione manuale.
- Per uno zaino, sostituisci il petto con backpack o self. Per la terra, usa ground e coordinate della mappa come UO.GetX(), UO.GetY(), UO.GetZ() senza argomenti per la posizione attuale del personaggio.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.Print("Select the destination chest");
        UO.AddObject("chest");
        UO.Print("Select an item already at the desired position inside that chest");
        UO.AddObject("position_sample");
        var x = UO.GetX("position_sample");
        var y = UO.GetY("position_sample");
        UO.MassMove(350, 50, 0, "chest", x, y, 0);
        UO.Print("Drag one source item to start the transfer");
        return null;
    }
}
```

### 7. Dal baule al suolo: seleziona un luogo con il mouse - scrittura diretta

**Parametri e flusso di esecuzione:**

- ritardo=350 — almeno 350 ms tra richieste successive. quantità=50 - fino a 50 singoli articoli/intere pile, incluso un campione; queste non sono unità 50 dello stesso gruppo.
- Dopo l'attivazione MassMove, raccogli l'oggetto dal baule aperto e posizionalo a terra con il mouse. Il suo tipo e la cassa originale sono determinati dal modello; Le destinazioni mondiali X/Y/Z vengono ricordate nella posizione di questo ripristino.
- I restanti oggetti dello stesso tipo caricati da questo baule vengono inviati allo stesso punto a terra. Il contenuto dei sacchetti annidati e di altri tipi non viene influenzato. Per tutti gli elementi corrispondenti, sostituire 50 con 0.
- MassMove non ha valore di ritorno. La procedura termina dopo l'attivazione della modalità, la coda continua a funzionare nel client. Il messaggio finale conta le richieste inviate, non le conferme del server. Per cancellare la coda rimanente, chiamare UO.MassMove().

```csharp
UO.MassMove(350, 50);
UO.Print("Drag one item from the chest onto the ground");
```
