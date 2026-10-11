[Українська](API-UO-GetWorldItems) · [Русский](RU-API-UO-GetWorldItems) · [English](EN-API-UO-GetWorldItems) · [Deutsch](DE-API-UO-GetWorldItems) · [Français](FR-API-UO-GetWorldItems) · [Italiano](IT-API-UO-GetWorldItems) · [Español](ES-API-UO-GetWorldItems) · [繁體中文](ZH-TW-API-UO-GetWorldItems) · [日本語](JA-API-UO-GetWorldItems) · [한국어](KO-API-UO-GetWorldItems)

# UO.GetWorldItems

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetWorldItems();
dynamic UO.GetWorldItems(object? arg0);
dynamic UO.GetWorldItems(object? arg0, object? arg1);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Restituisce un array ID di elementi del mondo o il contenitore selezionato.

## Parametri

- `type` - Primo argomento della forma filtrata: graphic/type, -1 o 0xFFFF - qualsiasi. Questo non è serial. Senza tutti gli argomenti, viene utilizzato un modulo separato senza filtri.
- `color` - Tonalità; predefinito - 1, qualsiasi colore. 0xFFFF accetta anche qualsiasi hue.
- `distance` — Raggio nelle celle lungo X/Y. Valore negativo o assenza utilizzare FindDistance; 0 significa la stessa cella. Per un contenitore, viene controllata la distanza dal contenitore, non i suoi X/Y interni.
- `container` - Impostazione predefinita a terra. ground, numerico 0/1 e le loro corde sono rettificate. backpack, my e numerico -1 sono il contenuto diretto dello zaino. Seriale/stringa esadecimale/alias del contenitore: il suo contenuto diretto; self seleziona gli elementi il ​​cui genitore è un personaggio. Un nome sconosciuto e uno zaino mancante danno un array vuoto, non una terra.
- `nearest` — Predefinito false. true ordina per distanza, quindi per numerico serial. Per un contenitore, la distanza per tutti i risultati è la stessa.
- `maxZ` — Differenza di altezza consentita rispetto a self. Valore negativo o assenza utilizzare FindVertical; 0 richiede la stessa altezza. In un contenitore viene presa l'altezza del contenitore stesso.

## Valore restituito

Array<int> - serial/ID elementi, non type, coordinate o importo. Un array vuoto senza corrispondenze. GetWorldItems() restituisce tutti gli articoli caricati all'esterno dei contenitori senza Ignore/range/height; GetWorldItems(type,...) utilizza i filtri elencati e Ignore. NPC/giocatori non sono inclusi in nessun modulo.

## Comportamento

- Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.
- Array - array con indici a partire da 0. Salvalo in var, controlla ArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.
- La foto FindItem/FindCount/GetFoundItems non cambia. La squadra non apre il contenitore né esamina i sacchi chiusi.
- Per disabilitare le restrizioni, -1 non è sufficiente: si tratta della selezione dell'impostazione corrente, non del raggio infinito. Specificare la distanza non negativa desiderata/maxZ oppure utilizzare il modulo senza argomenti per tutti gli oggetti terrestri caricati.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Conta tutti gli oggetti terrestri caricati - script diretto

**Parametri e flusso di esecuzione:**

- Nessun parametro: modulo speciale senza filtri.
- Il risultato non indica tutti gli elementi della mappa o del server. Ignore non si applica qui.

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Trova lo stack più vicino del tipo e della funzione di script colore desiderati

**Parametri e flusso di esecuzione:**

- type=0x0EED — oro, colore=-1 — qualsiasi; distanza=5, contenitore=ground, più vicino=true, maxZ=3.
- La prima voce è l'elemento non ignorabile con la corrispondenza più vicina; la distanza non controlla i muri né ostacola l'accessibilità.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetWorldItems(0x0EED, -1, 5, "ground", true, 3);
    if (Truth(ArrayLength(items) > 0))
    {
        var item = items[0];
        if (Truth(UO.Exists(item)))
        {
            UO.Print("Nearest ID: 0x" + Hex(item));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Conta il contenuto diretto dello zaino - classe di script

**Parametri e flusso di esecuzione:**

- Qualsiasi type/colore; my seleziona uno zaino. La distanza 20 e la differenza Z 255 si riferiscono al contenitore. false conserva l'ordine originale.
- Vengono conteggiati gli oggetti diretti, non le unità in pile e non il contenuto dei sacchetti annidati. Senza uno zaino, viene restituito un Array vuoto.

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
        var items = UO.GetWorldItems(-1, -1, 20, "my", false, 255);
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
