[Українська](API-UO-FindTypesArrayEx) · [Русский](RU-API-UO-FindTypesArrayEx) · [English](EN-API-UO-FindTypesArrayEx) · [Deutsch](DE-API-UO-FindTypesArrayEx) · [Français](FR-API-UO-FindTypesArrayEx) · [Italiano](IT-API-UO-FindTypesArrayEx) · [Español](ES-API-UO-FindTypesArrayEx) · [繁體中文](ZH-TW-API-UO-FindTypesArrayEx) · [日本語](JA-API-UO-FindTypesArrayEx) · [한국어](KO-API-UO-FindTypesArrayEx)

# UO.FindTypesArrayEx

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.FindTypesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

In un attraversamento cerca grafici, colori e contenitori diversi e restituisce quello trovato ID. L'elenco completo viene letto tramite GetFoundItems.

## Parametri

- `ObjTypes` - Grafico/body, non elemento serial. 0..65534 - grafica specifica; -1 o 0xFFFF - qualsiasi. Anche altri negativi int in questo client rimuovono il filtro.
- `Colors` — Tonalità, non il numero di elementi. 0 - oggetto non verniciato; -1 o 0xFFFF - qualsiasi hue. Anche gli altri negativi int rimuovono il filtro colorato.
- `Containers` - Terra: UO.Ground(), 0, -1, 0xFFFFFFFF o corda ground. Backpack: string backpack or its serial. Sono accettati i valori decimali/esadecimali serial e il nome AddObject. my seleziona l'intero inventario del suo personaggio, compreso l'equipaggiamento e le borse annesse. Un nome sconosciuto causa un errore di script. Controlla il serial risultante: l'esplicito 0 seleziona il terreno. I nomi ground/backpack sono più chiari delle designazioni numeriche, che differiscono tra le famiglie di comandi.
- `InSub` - Obbligatorio true/false (1/0). false - contenuto diretto di uno specifico contenitore; true – caricati anche sacchi annidati. Per la terra la ricorsione non cambia nulla. my seleziona già tutto l'inventario del personaggio.

## Valore restituito

int: serial prima corrispondenza nell'ordine di attraversamento locale; 0 se non ci sono corrispondenze. Non graphic, conteggio, array o bool. Controlla il risultato != 0, non il risultato == true o il risultato == 1. Una pila è considerata un oggetto; Mobile: un oggetto e un'unità. L'ordine non implica vicinanza e non è garantito tra le ricerche.

## Comportamento

- Viene passato l'array; un singolo valore viene anche trattato come un array di un elemento. dichiarando i valori della variabile[1] si creano gli indici 0 e 1: riempili ciascuno. Tipi e colori sono opzioni indipendenti, non coppie per indice. Una maschera "qualsiasi" in qualsiasi posizione o un array vuoto di tipi/colori rimuove questo filtro. Una serie vuota di contenitori seleziona l'inventario del personaggio. Le ripetizioni e le intersezioni dei contenitori non duplicano ID.
- Sono necessari tutti e quattro gli argomenti posizionali. Non sono presenti argomenti facoltativi.
- Earth utilizza FindDistance e FindVertical di questo script, esclude self e include l'oggetto e il cellulare appropriati. La ricerca all'interno di un contenitore specifico non applica questi limiti di distanza/altezza. In entrambi i casi sono esclusi Ignore e gli oggetti distrutti.
- Prima del bypass, FindItem, FindCount, FindFullQuantity e GetFoundItems vengono cancellati. Si riferiscono quindi a questa ricerca; la ricerca vuota lascia zeri e un array vuoto. FindFullQuantity riassume il numero massimo di articoli (1, Importo) e per 1 per dispositivi mobili. FindQuantity legge la quantità corrente FindItem. Salva GetFoundItems se, dopo un'altra ricerca, la lista precedente è ancora necessaria.
- Il ponte attraversa gli elementi caricati una volta, quindi Mobile se è selezionata la terra. Il tipo, il colore e almeno un contenitore devono corrispondere. Un oggetto viene conteggiato una volta, anche se soddisfa diverse condizioni. Non esiste una traversata completa e ripetuta del mondo per ciascuna combinazione.
- Vengono letti solo i dati ricevuti dal client. I contenitori non si aprono, le celle della mappa non si caricano, non avviene alcun trasferimento. Un risultato vuoto non prova che il forziere sul server sia vuoto. Se è necessario un collegamento attivo, seleziona Connected: la ricerca stessa legge lo stato locale.
- La prima corrispondenza locale viene archiviata qui; un nome sconosciuto non sposta la ricerca sullo zaino. Ground accetta anche 0; il tuo FindDistance predefinito 18, massimo 255. Queste sono le caratteristiche di questo cliente.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Due grafici a terra: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- i tipi contengono oro 0x0EED e perla nera 0x0F7A; un colore=-1 - qualsiasi hue, uno Ground - terra. false non cambia nulla sulla terra. Si applicano i limiti di ricerca attuali. ID, vengono emessi il numero di oggetti e la somma delle unità.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0EED;
types[1] = 0x0F7A;
dynamic[] colors = new dynamic[checked((int)(0) + 1)];
colors[0] = -1;
dynamic[] containers = new dynamic[checked((int)(0) + 1)];
containers[0] = UO.Ground();
var first = UO.FindTypesArrayEx(types, colors, containers, false);
UO.Print(Hex(first));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. Oro nello zaino e a terra - funzione script

**Parametri e flusso di esecuzione:**

- tipi: solo oro; colori: qualsiasi hue. Container - backpack e terra; true include sacchetti annidati. Vengono emessi oggetti/pile e unità da entrambe le aree, ciascun oggetto viene conteggiato una volta.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(0) + 1)];
    types[0] = 0x0EED;
    dynamic[] colors = new dynamic[checked((int)(0) + 1)];
    colors[0] = -1;
    dynamic[] containers = new dynamic[checked((int)(1) + 1)];
    containers[0] = "backpack";
    containers[1] = UO.Ground();
    UO.FindTypesArrayEx(types, colors, containers, true);
    UO.Print(Convert.ToString(UO.FindCount()));
    UO.Print(Convert.ToString(UO.FindFullQuantity()));
    return null;
}
```

### 3. Funzione completa con elenco dei risultati - Classe di script

**Parametri e flusso di esecuzione:**

- SearchTypesIn(contenitore,firstType,secondType) restituisce un Array<int>, mentre il comando integrato restituisce un singolo int ID. La funzione completa sopra riempie gli array, cerca ricorsivamente e copia immediatamente GetFoundItems. Main controlla ogni ID memorizzato e lo emette.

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
        var items = SearchTypesIn("backpack", 0x0EED, 0x0F7A);
        foreach (var item in items)
        {
            if (Truth(UO.IsObjectExists(item)))
            {
                UO.Print(Hex(item));
            }
        }

        return null;
    }

    dynamic SearchTypesIn(dynamic container, dynamic firstType, dynamic secondType)
    {
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = container;
        UO.FindTypesArrayEx(types, colors, containers, true);
        return UO.GetFoundItems();
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
