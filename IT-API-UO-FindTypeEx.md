[Українська](API-UO-FindTypeEx) · [Русский](RU-API-UO-FindTypeEx) · [English](EN-API-UO-FindTypeEx) · [Deutsch](DE-API-UO-FindTypeEx) · [Français](FR-API-UO-FindTypeEx) · [Italiano](IT-API-UO-FindTypeEx) · [Español](ES-API-UO-FindTypeEx) · [繁體中文](ZH-TW-API-UO-FindTypeEx) · [日本語](JA-API-UO-FindTypeEx) · [한국어](KO-API-UO-FindTypeEx)

# UO.FindTypeEx

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.FindTypeEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

Cerca un grafico e un colore in un contenitore o per terra e restituisce quello trovato ID.

## Parametri

- `ObjType` - Grafico/body, non elemento serial. 0..65534 - grafica specifica; -1 o 0xFFFF - qualsiasi. Anche altri negativi int in questo client rimuovono il filtro.
- `Color` — Tonalità, non il numero di elementi. 0 - oggetto non verniciato; -1 o 0xFFFF - qualsiasi hue. Anche gli altri negativi int rimuovono il filtro colorato.
- `Container` - Terra: UO.Ground(), 0, -1, 0xFFFFFFFF o corda ground. Backpack: string backpack or its serial. Sono accettati i valori decimali/esadecimali serial e il nome AddObject. my seleziona l'intero inventario del suo personaggio, compreso l'equipaggiamento e le borse annesse. Un nome sconosciuto causa un errore di script. Controlla il serial risultante: l'esplicito 0 seleziona il terreno. I nomi ground/backpack sono più chiari delle designazioni numeriche, che differiscono tra le famiglie di comandi.
- `InSub` - Obbligatorio true/false (1/0). false - contenuto diretto di uno specifico contenitore; true – caricati anche sacchi annidati. Per la terra la ricorsione non cambia nulla. my seleziona già tutto l'inventario del personaggio.

## Valore restituito

int: serial prima corrispondenza nell'ordine di attraversamento locale; 0 se non ci sono corrispondenze. Non graphic, conteggio, array o bool. Controlla il risultato != 0, non il risultato == true o il risultato == 1. Una pila è considerata un oggetto; Mobile: un oggetto e un'unità. L'ordine non implica vicinanza e non è garantito tra le ricerche.

## Comportamento

- Sono necessari tutti e quattro gli argomenti posizionali. Non sono presenti argomenti facoltativi.
- Earth utilizza FindDistance e FindVertical di questo script, esclude self e include l'oggetto e il cellulare appropriati. La ricerca all'interno di un contenitore specifico non applica questi limiti di distanza/altezza. In entrambi i casi sono esclusi Ignore e gli oggetti distrutti.
- Prima del bypass, FindItem, FindCount, FindFullQuantity e GetFoundItems vengono cancellati. Si riferiscono quindi a questa ricerca; la ricerca vuota lascia zeri e un array vuoto. FindFullQuantity riassume il numero massimo di articoli (1, Importo) e per 1 per dispositivi mobili. FindQuantity legge la quantità corrente FindItem. Salva GetFoundItems se, dopo un'altra ricerca, la lista precedente è ancora necessaria.
- Il ponte attraversa gli elementi caricati una volta, quindi Mobile se è selezionata la terra. Il tipo, il colore e almeno un contenitore devono corrispondere. Un oggetto viene conteggiato una volta, anche se soddisfa diverse condizioni. Non esiste una traversata completa e ripetuta del mondo per ciascuna combinazione.
- Vengono letti solo i dati ricevuti dal client. I contenitori non si aprono, le celle della mappa non si caricano, non avviene alcun trasferimento. Un risultato vuoto non prova che il forziere sul server sia vuoto. Se è necessario un collegamento attivo, seleziona Connected: la ricerca stessa legge lo stato locale.
- La prima corrispondenza locale viene archiviata qui; un nome sconosciuto non sposta la ricerca sullo zaino. Ground accetta anche 0; il tuo FindDistance predefinito 18, massimo 255. Queste sono le caratteristiche di questo cliente.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Contenuto diretto dello zaino - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- 0x0EED - oro, -1 - qualsiasi hue; backpack/false esclude i sacchetti annidati. Le tre righe restituiscono il primo ID in esadecimale senza 0x, il numero di oggetti e la somma di quelli. Due pile di 20 e 50: oggetti 2, unità 70.

```csharp
var item = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print(Hex(item));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. Funzione di ricerca sul terreno a tempo pieno - Funzione script

**Parametri e flusso di esecuzione:**

- raggio=5 e altezza=10 operano all'interno di FindGoldNearSelf. Infine ripristina entrambi i limiti anche in caso di reso o errore. La funzione restituisce serial oro o 0; Controlli principali != 0 prima dell'output.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = FindGoldNearSelf(5, 10);
    if (Truth(item != 0))
    {
        UO.Print(Hex(item));
    }
    else
    {
        UO.Print("Empty");
    }

    return null;
}

dynamic FindGoldNearSelf(dynamic radius, dynamic height)
{
    var oldDistance = UO.FindDistance();
    var oldVertical = UO.FindVertical();
    try
    {
        UO.FindDistance(radius);
        UO.FindVertical(height);
        return UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldVertical);
    }
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Nome del contenitore e contenitori nidificati: classe di script

**Parametri e flusso di esecuzione:**

- GetSerial consente backpack; il controllo dello zero impedisce la selezione casuale del terreno. AddObject salva ID come search_bag. true include sacchetti annidati. GetFoundItems memorizza un array separato; IsObjectExists ricontrolla ogni ID.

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
        var bag = UO.GetSerial("backpack");
        if (Truth(bag != "0x00000000"))
        {
            UO.AddObject("search_bag", bag);
            UO.FindTypeEx(0x0EED, -1, "search_bag", true);
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                if (Truth(UO.IsObjectExists(item)))
                {
                    UO.Print(Hex(item));
                }
            }
        }

        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
