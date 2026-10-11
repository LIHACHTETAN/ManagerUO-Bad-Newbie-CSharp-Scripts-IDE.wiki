[Українська](API-UO-ClientHide) · [Русский](RU-API-UO-ClientHide) · [English](EN-API-UO-ClientHide) · [Deutsch](DE-API-UO-ClientHide) · [Français](FR-API-UO-ClientHide) · [Italiano](IT-API-UO-ClientHide) · [Español](ES-API-UO-ClientHide) · [繁體中文](ZH-TW-API-UO-ClientHide) · [日本語](JA-API-UO-ClientHide) · [한국어](KO-API-UO-ClientHide)

# UO.ClientHide

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.ClientHide(object? arg0);
```

Nasconde serial un oggetto caricato o un altro personaggio solo nella visualizzazione ClassicUO, inclusi contenitori, bambole di carta e oggetti equipaggiati.

## Parametri

- `ObjID` — Seriale dell'oggetto specifico caricato: int o stringa esadecimale/decimale. Questo non è graphic/type. Per un nome salvato, utilizzare GetSerial(nome). Il parametro è obbligatorio; la vista non appare.

## Valore restituito

int 1 dopo aver trasmesso il comando della plancia. Il risultato storico non conferma la presenza dell'oggetto: anche per un bridge serial o self sconosciuto restituisce un errore e il runtime restituisce 1. Non utilizzare questo valore come test per nascondersi con successo. I metadati di compatibilità mostrano object?.

## Comportamento

- È richiesto esattamente un argomento. Per selezionare con il mouse, utilizzare UO.Hide().
- Hide(serial) agisce immediatamente su un oggetto caricato noto. Passa serial di uno stack/oggetto specifico anziché graphic/type. Lo stack selezionato viene completamente nascosto, indipendentemente dall'importo.
- L'articolo rimane nel contenitore: quantità, proprietario, contenuto e stato del server non cambiano. FindType/GetContent riesce ancora a trovarlo. Nascondere non è un filtro di ricerca, un riporto, un'eliminazione, una capacità di nascondere o un'invisibilità lato server.
- Il contenitore normale, la finestra di scambio e la griglia del bottino non disegnano l'oggetto nascosto e non accettano clic/trascinamenti su di esso. Il flag persiste quando la finestra viene ricostruita e riaperta mentre è in uso lo stesso oggetto caricato.
- L'oggetto equipaggiato scompare dalla bambola di carta, dalla piccola fessura e dall'immagine del personaggio. Resta equipaggiato: il layer, l'armatura e lo stato sul server non cambiano. La veste nascosta non si sovrappone più alla biancheria intima. L'immagine del personaggio nel gestore viene aggiornata utilizzando lo stesso flag; l'elenco delle attrezzature effettive rimane disponibile.
- Hide non nasconde il proprio carattere, il proprio territorio e la propria statica. L'inesistente serial dà un messaggio. Nascondere la borsa stessa non chiude la finestra del contenuto già aperta, né nasconde automaticamente ogni articolo incluso.
- Non esiste un comando Scopri separato nell'attuale API. Nascondere appartiene all'istanza dell'oggetto caricato: rimuoverlo dal mondo client e caricarlo nuovamente (ad esempio, quando ci si ricollega) reimposta il flag. La semplice chiusura/apertura di un baule non è un modo garantito per restituire un articolo.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Nascondi elemento con il noto ID - script diretto

**Parametri e flusso di esecuzione:**

- ObjID è un elemento specifico, non il suo type. Scompare dal display, rimanendo nel suo contenitore.

```csharp
var item = 0x40001234;
if (Truth(UO.Exists(item)))
{
    UO.ClientHide(item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Nascondi stack trovato - Funzione script

**Parametri e flusso di esecuzione:**

- FindType cerca graphic 0x0EED di qualsiasi colore in backpack. Il serial restituito viene trasmesso a ClientHide; l'intero stack è completamente nascosto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        UO.ClientHide(item);
        UO.Print("Amount is still: " + Convert.ToString(UO.GetQuantity(item)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Utilizza Oggetto con nome - Classe script

**Parametri e flusso di esecuzione:**

- GetSerial risolve il nome della decorazione precedentemente salvata. L'oggetto deve prima essere caricato, ad esempio aprendo il suo contenitore.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.ClientHide(item);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
