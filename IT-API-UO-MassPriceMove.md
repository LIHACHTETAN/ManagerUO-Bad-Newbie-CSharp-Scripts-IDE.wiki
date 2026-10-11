[Українська](API-UO-MassPriceMove) · [Русский](RU-API-UO-MassPriceMove) · [English](EN-API-UO-MassPriceMove) · [Deutsch](DE-API-UO-MassPriceMove) · [Français](FR-API-UO-MassPriceMove) · [Italiano](IT-API-UO-MassPriceMove) · [Español](ES-API-UO-MassPriceMove) · [繁體中文](ZH-TW-API-UO-MassPriceMove) · [日本語](JA-API-UO-MassPriceMove) · [한국어](KO-API-UO-MassPriceMove)

# UO.MassPriceMove

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.MassPriceMove();
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Abilita il trasferimento di massa di articoli di un TYPE con prezzi automatici nell'inventario del tuo fornitore. La fonte è determinata dal primo trasferimento manuale. Ciascuna pila viene trasferita interamente ed è considerata un elemento; dopo la sua richiesta di prezzo, il cliente risponde e solo dopo continua la coda.

## Parametri

- `delay` — Il primo parametro è il ritardo tra le richieste di trasferimento in millisecondi, un numero intero da 0 a 2147483647. 350 significa 0,35 secondi. Con 0 non viene inviato più di un carry successivo per frame di gioco. Nessun ritardo viene aggiunto a GrabDelay. Un valore negativo disabilita la modalità e cancella la coda; per lo spegnimento è preferibile una chiara notazione UO.MassPriceMove().
- `quantity` - Il secondo parametro è il limite TOTALE dei singoli articoli (articoli), compreso il primo trasferimento manuale. Una pila/pila è considerata un articolo, indipendentemente dalla quantità contenuta. 50 significa fino a 50 pile intere o 50 singoli elementi. Lo stack NON viene diviso a questo limite. 0 - tutti gli articoli adatti. Non sono ammessi valori negativi.
- `type` - Il terzo parametro è il codice del tipo di oggetto (Grafico/Tipo), il numero intero 0..65535, ad esempio 0x0EED o la stringa "0x0EED" per l'oro. Questo NON è serial/ID e NON il nome AddObject. 0 determina il tipo mediante il primo trasferimento manuale. Con un tipo esplicito, il trascinamento di un altro tipo non attiva la coda; La modalità continua ad attendere un elemento adatto.
- `price` — Il quarto parametro richiesto è il prezzo intero 0..2147483647 per ogni articolo/pila completo visualizzato. 0 significa libero, senza spegnimento. Il prezzo negativo viene rifiutato.
- `destination` - Il quinto parametro opzionale è serial o il nome salvato del contenitore nell'inventario del tuo fornitore. Se assente viene prelevato dal reset manuale. Uno zaino normale, una cassa a terra e destinazione=0 qui vengono deviati: è impossibile stabilire un prezzo a terra.
- `x` - Sesto parametro - X all'interno del contenitore del venditore: -1 o 65535 per il posizionamento automatico, altrimenti 0..65535. Indicato solo insieme a Y e Z.
- `y` - Settimo parametro - Y all'interno del contenitore del venditore: -1/65535 per il posizionamento automatico, altrimenti 0..65535. Indicato solo insieme a X e Z.
- `z` — L'ottavo parametro è l'altezza -128..127, all'interno del contenitore solitamente 0. Senza X/Y/Z espliciti, con una determinata destinazione, vengono utilizzati -1,-1,0; Quando si assegna manualmente, viene presa la posizione di ripristino.

## Valore restituito

void: nessun valore. Attiva MassPriceMove abilita l'attesa manuale del campione. I messaggi di trasferimento e di prezzo indicano le richieste inviate e non una garanzia di accettazione da parte del server.

## Comportamento

- Forme con argomenti 0, 4, 5 o 8. Ordine esatto: ritardo, quantità, type, prezzo, destinazione, x, y, z. Le triple di coordinate parziali non sono supportate.
- Innanzitutto, chiama il comando, quindi prendi e trascina l'intero elemento appropriato. Digita 0 lo ricorda TYPE; un tipo esplicito ignora gli avvolgimenti manuali di altri tipi. La fonte è sempre tratta dal primo elemento idoneo.
- La quantità comprende il primo articolo manuale. 50 significa 50 pile piene da 100, non 50 unità dallo stack. 0 - tutti gli oggetti diritti adatti. Il colore non viene filtrato e i contenitori nidificati non vengono espansi.
- Si applicano le regole di riconoscimento della richiesta di prezzo AllPrice, tra cui ASCII/Unicode e 10-second wait. Ritardo pausa - intervallo minimo: un server lento lo aumenta per non confondere i prezzi.
- Non è necessario abilitare la modalità generale AllPrice. Il prezzo di questa operazione ha la precedenza su AllPrice. Non è consigliabile modificare il prezzo AllPrice o trasferire manualmente articoli aggiuntivi durante la coda: una risposta sconosciuta o un guasto del server interrompono la coda.
- MassPriceMove() disattiva la coda di trasferimento corrente e annulla la risposta del prezzo in sospeso; viene mantenuta la AllPrice generale, se abilitata separatamente. TerminateAll() disattiva entrambe le modalità. Questa è una coda in comune con MassMove: la nuova attivazione sostituisce quella vecchia.
- Se la richiesta di prezzo non viene riconosciuta, il comando lascia la finestra di dialogo per l'inserimento manuale e interrompe ulteriori trasferimenti. Anche il guasto del server, la morte, la modifica della mappa e l'oggetto/contenitore non disponibile smettono di funzionare.
- Richiamare correttamente lo stesso comando ripetutamente, mentre la modalità è ancora in attesa del primo trascinamento del mouse, disattiva l'attesa: Disattiva MassMove/MassPriceMove appare direttamente nella finestra di gioco. La chiamata successiva riattiva la modalità. Dopo il primo trasferimento, utilizza il modulo senza argomenti per interrompere la coda rimanente. Le richieste già inviate non vengono annullate.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Muovi 50 pile con prezzo, determinando il tipo con il mouse - script diretto

**Parametri e flusso di esecuzione:**

- ritardo=350 ms; quantità=50 dei singoli articoli, compreso il primo manuale; type=0 ricorda TYPE campione; prezzo=125 per ogni articolo intero.
- mancano destinazione e coordinate: trascina il campione direttamente nell'inventario del tuo venditore.
- Se gli stack originali sono 100, verrà trasferito un massimo di 50 stack completi. Ognuno riceve un prezzo 125 dopo la richiesta del server.

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

### 2. Tutti gli articoli di un tipo noto nella borsa del venditore selezionata - funzione script

**Parametri e flusso di esecuzione:**

- AddObject ti chiede di selezionare una borsa del venditore e la salva come borsa_venditore. Questa è la destinazione ID; type rimane il codice 0x0F7A.
- ritardo=500, quantità=0 senza limiti, type=0x0F7A, prezzo=250, destinazione=vendor_bag.
- X/Y/Z mancanti: -1,-1,0. Per avviare una coda, trascina manualmente un elemento del tipo appropriato; da esso si determina la borsa originaria.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("vendor_bag");
    UO.MassPriceMove(500, 0, "0x0F7A", 250, "vendor_bag");
    UO.Print("Now drag one matching item from the source");
    return null;
}
```

### 3. Specificare tutti gli otto parametri e la posizione all'interno della borsa: classe dello scenario

**Parametri e flusso di esecuzione:**

- ritardo=350 ms; quantità=10 articoli completi; type=itemType=0x0EED; prezzo=1000 per ogni stack completo.
- destinazione=vendorBag è il vero ID delle borse del tuo venditore, sostituisci l'esempio. Questo è il quinto parametro, non il quarto.
- x=60, y=70 è il posto all'interno di questa borsa, z=0. Queste non sono le coordinate del personaggio sulla mappa.
- Una volta richiamato, trascina e rilascia manualmente il campione appropriato dalla sorgente. Se il server rifiuta il posizionamento, ulteriori richieste vengono interrotte.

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
        var itemType = "0x0EED";
        var vendorBag = "0x40005678";
        UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0);
        return null;
    }
}
```

### 4. Annulla coda e risposta al prezzo in attesa - script diretto

**Parametri e flusso di esecuzione:**

- Senza argomenti, il comando disattiva la coda generale dei trasferimenti di massa e cancella la risposta sul prezzo in sospeso.
- I prezzi e i trasferimenti già accettati dal server non vengono ripristinati. Per interrompere altre procedure e abilitate separatamente AllPrice, utilizzare UO.TerminateAll().

## Elenchi Shop / Elenchi di acquisto e vendita

[Shop liste / Liste di acquisto e vendita](IT-Shop-Lists)

```csharp
UO.MassPriceMove();
```
