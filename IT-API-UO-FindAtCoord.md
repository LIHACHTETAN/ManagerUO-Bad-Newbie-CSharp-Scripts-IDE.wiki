[Українська](API-UO-FindAtCoord) · [Русский](RU-API-UO-FindAtCoord) · [English](EN-API-UO-FindAtCoord) · [Deutsch](DE-API-UO-FindAtCoord) · [Français](FR-API-UO-FindAtCoord) · [Italiano](IT-API-UO-FindAtCoord) · [Español](ES-API-UO-FindAtCoord) · [繁體中文](ZH-TW-API-UO-FindAtCoord) · [日本語](JA-API-UO-FindAtCoord) · [한국어](KO-API-UO-FindAtCoord)

# UO.FindAtCoord

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.FindAtCoord(object? arg0, object? arg1);
```

Cerca gli oggetti del mondo caricati su un esatto riquadro X/Y della mappa corrente.

## Parametri

- `X` — coordinata mondiale orizzontale, int 0..65535. Obbligatorio; questi non sono pixel della finestra contenitore.
- `Y` è la coordinata verticale del mondo, int 0..65535. Necessario. Non ci sono opzioni aggiuntive per Z, mappa, type o raggio.

## Valore restituito

int - serial il primo elemento corrispondente nell'elenco dei risultati di quel cliente. 0: nessuna corrispondenza, carattere mancante/eliminato o coordinate esterne a 0..65535. Questo è il ID dell'oggetto, non il type, la quantità o bool. Tutti i bit 32 vengono salvati; controlla != 0, non == true e non > 0. Lo stesso ID viene scritto in FindItem().

## Comportamento

- Controlla gli oggetti non eliminati a terra e sul cellulare, incluso il personaggio stesso in questa cella. Sono esclusi i contenuti di contenitori e oggetti indossati: i loro X/Y non possono essere considerati coordinate mondiali. I seriali sono esclusi dalla lista Ignore.
- Tutte le altezze Z ai dati X/Y sono adatte. FindDistance e FindVertical non limitano questa ricerca alla cella esatta. Sono visibili solo gli oggetti caricati del mondo attuale; le mappe orizzontali, statiche e di altro tipo non vengono caricate. I pacchetti non vengono inviati, la destinazione non viene aperta, gli elementi non vengono spostati.
- Ogni chiamata cancella prima la ricerca precedente. FindCount() conta gli oggetti, FindFullQuantity() somma le unità negli stack (Mobile ne aggiunge uno), GetFoundItems() restituisce quelli trovati serial. Viene cercato prima l'elemento, poi Mobile; all'interno delle raccolte si applica l'ordine di enumerazione corrente. Salva l'elenco per la ricerca successiva che sostituisce i risultati.
- L'ordine di selezione e i filtri sopra descrivono l'implementazione di questo client.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Ottieni uno ID - script diretto

**Parametri e flusso di esecuzione:**

- 1445 e 1690 sono esempi di X/Y del mondo: sostituiscili con il tuo cellulare. id ne salva uno serial; HEX lo restituisce in esadecimale. != 0 controlla la presenza del risultato, non della quantità.

```csharp
var id = UO.FindAtCoord(1445, 1690);
if (Truth(id != 0))
{
    UO.Print(Hex(id));
}
else
{
    UO.Print("No loaded object");
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Visualizza tutti gli oggetti su un quadrato di caratteri - funzione script

**Parametri e flusso di esecuzione:**

- x/y vengono letti dal carattere; ids salva l'elenco delle ricerche correnti. Ogni ID rappresenta un oggetto, incluso l'intero stack. GetType(id) legge graphic/body. Gli articoli non sono selezionati o utilizzati.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX("self");
    var y = UO.GetY("self");
    UO.FindAtCoord(x, y);
    var ids = UO.GetFoundItems();
    foreach (var id in ids)
    {
        UO.Print(Hex(id) + " type=" + Hex(UO.GetType(id)));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3. Funzione completa CountGraphicAt - classe di script

**Parametri e flusso di esecuzione:**

- CountGraphicAt(x, y, graphic) cerca una cella una volta, scorre la ID salvata e conta gli oggetti con la grafica desiderata. graphic=0x0EED – oro. Viene restituito il numero di oggetti/pile, non la somma di quelli e non true/false; una pila ne fa una. La funzione è completamente definita dopo Main.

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
        var count = CountGraphicAt(1445, 1690, 0x0EED);
        UO.Print("Objects/stacks: " + Convert.ToString(count));
        return null;
    }

    dynamic CountGraphicAt(dynamic x, dynamic y, dynamic graphic)
    {
        UO.FindAtCoord(x, y);
        var ids = UO.GetFoundItems();
        var count = 0;
        foreach (var id in ids)
        {
            if (Truth(UO.GetType(id) == graphic))
            {
                count += 1;
            }
        }

        return count;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
