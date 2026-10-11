[Українська](API-UO-FindList) · [Русский](RU-API-UO-FindList) · [English](EN-API-UO-FindList) · [Deutsch](DE-API-UO-FindList) · [Français](FR-API-UO-FindList) · [Italiano](IT-API-UO-FindList) · [Español](ES-API-UO-FindList) · [繁體中文](ZH-TW-API-UO-FindList) · [日本語](JA-API-UO-FindList) · [한국어](KO-API-UO-FindList)

# UO.FindList

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.FindList(object? arg0);
string UO.FindList(object? arg0, object? arg1);
string UO.FindList(object? arg0, object? arg1, object? arg2);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Cerca elementi scaricati o cellulari su più type/hue. Restituisce il primo serial come stringa e memorizza l'intero risultato ordinato per FindItem, FindCount e GetFoundItems.

## Parametri

- `list` — Nome dell'insieme non vuoto AddFindList; o un array piatto di numerici type; o una stringa di tipi delimitati da |, virgola, punto e virgola o spazio, ad esempio "0x0EED|0x0F7A". I tipi di array/stringhe utilizzano qualsiasi hue. Le coppie [type,hue] all'interno di un array non sono supportate; per hue, crea un set con nome. L'ordine delle voci determina la priorità. Graphic/type of the item either body mobile rather than its serial. Tipicamente int 0..65535, incluso 0x0EED; -1 or 0xFFFF means any type when searching. Fornire un valore per voce. Diversi tipi vengono aggiunti da chiamate separate.
- `container` — Predefinito -1: oggetti il ​​cui contenitore principale è un personaggio (inclusi borse e attrezzature nidificate). "my" = -1. ground, "ground", UO.Ground(), numerico 0 o 1 seleziona il mondo: oggetti a terra e mobili, tranne self. "backpack" o serial del contenitore >1 cerca solo il contenuto diretto, senza ricorsione. The object alias resolves to serial; un alias errato può dare 0, quindi verificalo preventivamente con GetSerial.
- `distance` — Raggio non negativo delle celle di max(abs(dx),abs(dy)); diagonale: una cella. Valido per la ricerca ground; il contenuto diretto del contenitore non è limitato dalla distanza. Per impostazione predefinita e con un argomento negativo, viene preso UO.FindDistance(). 0 - lo stesso X/Y.
- `notoriety` — Predefinito - 1, qualsiasi codice. Un singolo numero, la stringa "5|6" o un array semplice di numeri specifica i codici cellulari consentiti; Con questo filtro gli articoli vengono esclusi. Codici: 0 sconosciuto, 1 innocente, 2 alleato, 3 grigio, 4 criminale, 5 nemico, 6 assassino, 7 invulnerabile; il significato della relazione è determinato dal server. Una maschera vuota /any/-1 senza codici specifici non limita. Quando si mescolano caratteri jolly e codici, i codici specifici rimangono una limitazione. I token non numerici vengono ignorati accanto a quelli validi; una maschera di soli token errati non trova nulla.
- `nearest` — Predefinito false. false/0: prima la priorità della voce dell'elenco, poi la priorità inferiore serial. true/1: Prima la distanza, poi la priorità di registrazione, quindi serial. Questo è un ordine, non un filtro aggiuntivo.
- `maxZ` — Differenza assoluta accettabile tra Z e il carattere, compreso. L'argomento predefinito o negativo è UO.FindVertical(); 0 consente solo lo stesso Z. Per un contenitore serial esplicito >1, prendi Z del contenitore caricato (se non ce n'è, Z cose); per le altre modalità - candidato Z. Le coordinate di una cosa in Gump non sono l'altezza del mondo.
- `includeIgnored` — Per impostazione predefinita false: serial da Ignore di questo runtime sono esclusi. true/1 li include solo in questa ricerca e non cancella Ignore.

## Valore restituito

string: hex-serial del primo risultato (ad esempio "0x40000011") o la stringa vuota "" se non ci sono corrispondenze. Questo è ID, non type, quantità e non bool: controlla il risultato != "", non il risultato == true. Con una normale query non vuota, FindItem memorizza lo stesso numero ID, FindCount() - il numero di oggetti distinti, GetFoundItems() - un array del loro numero serial.

## Comportamento

- argomenti posizionali da 1 a 7; Puoi saltare solo la coda. Per specificare maxZ, passare esplicitamente gli argomenti precedenti. La ricerca è sincrona in base allo stato caricato localmente: non apre il contenitore, non carica il contenuto, non controlla la linea di vista/disponibilità e non attacca.
- Ogni oggetto viene incluso una volta, anche se soddisfa diverse regole. La sua priorità è la prima voce corrispondente. Il nome sconosciuto tenta di essere analizzato come una stringa di tipo; type/hue illeggibile causa un errore di conversione.
- Una query non vuota cancella i precedenti FindItem/FindCount/GetFoundItems prima della selezione; nessuna corrispondenza lascia risultati vuoti. Eccezione: un array vuoto o un elenco di stringhe vuoto restituisce "" PRIMA della ricerca e mantiene i risultati precedenti. Non contare FindCount come nuovo risultato dopo tale chiamata.
- La modifica delle definizioni di AddFindList/ClearFindList/DeleteFindList non modifica il set già trovato. L'altra ricerca in questo runtime sostituisce FindItem e l'array complessivo, quindi salva GetFoundItems prima della ricerca nidificata.
- Le definizioni sono nello stato del runtime dello script specificato. Un altro runtime indipendente ha il proprio set; chiudendo la finestra IDE non si cancellano queste regole. Questo non è un file di impostazioni o un elenco di oggetti di gioco globali.
- AddFindList aggiunge la voce alla fine; le ripetizioni non vengono cancellate. Per riapprovvigionare il tuo kit, chiama prima ClearFindList("nome"). La modifica delle definizioni non cancella FindItem/FindCount/GetFoundItems che sono già state ricevute.
- Il record memorizza i campi di testo. Il letterale numerico 0x0EED è memorizzato come "3821", la stringa "0x0EED" è memorizzata come "0x0EED". La ricerca converte entrambe le opzioni in un numero e DeleteFindList confronta il testo memorizzato. Utilizza lo stesso modulo per aggiungere ed eliminare.
- Il nome sconosciuto in FindList non è un set registrato vuoto: il motore tenta di analizzarlo come un elenco di tipi numerici. Un nome non numerico provoca un errore di conversione. Dopo aver eliminato l'ultima voce, crea un nuovo set prima di cercare quel nome.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Seleziona una risorsa per priorità e trasferisci uno stack - script diretto

**Parametri e flusso di esecuzione:**

- Al false l'oro ha la priorità sul secondo type anche a distanze maggiori. Il raggio 2 e maxZ=5 limitano i candidati; non garantiscono il diritto di ritiro della cosa.
- Questa è una vera e propria azione di gioco: viene trasferito solo il primo oggetto trovato. Il risultato MoveItem non significa che il server ha confermato l'intera mossa.

```csharp
BuildLoot();
var item = UO.FindList("loot", "ground", 2, -1, false, 5);
if (Truth(item == ""))
{
    return null;
}
var accepted = UO.MoveItem(item, 0, "backpack");
if (Truth(accepted == 0))
{
    UO.Print("Move was not accepted");
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Salva la mobile più vicina delle due notorietà - funzione script

**Parametri e flusso di esecuzione:**

- Sette parametri: due body, mondo, raggio 12, codici 5 o 6, il più vicino per primo, differenza Z non superiore a 10, ignorato escluso. C'è solo selezione e salvataggio; lo script attaccante deve verificare separatamente le condizioni adeguate.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.FindList("0x0190|0x0191", "ground", 12, "5|6", true, 10, false);
    if (Truth(target != ""))
    {
        UO.AddObject("candidate", target);
        UO.Print("Candidate: " + UO.GetName(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Conta azioni di diversi tipi da una classe di script array

**Parametri e flusso di esecuzione:**

- dichiarando i tipi di variabile[1] si creano gli indici 0 e 1 in questo motore. Vengono sommate le unità dei due tipi, non il numero di pile. backpack limitato ai contenuti diretti; Le borse inserite non sono incluse qui.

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0EED;
        types[1] = 0x0F7A;
        var first = UO.FindList(types, "backpack");
        var total = 0;
        if (Truth(first != ""))
        {
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                total += UO.FindCount(item);
            }
        }

        if (Truth(total < 100))
        {
            UO.Print("Stock below limit: " + Convert.ToString(total));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
