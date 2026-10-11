[Українська](API-UO-GetIgnoreList) · [Русский](RU-API-UO-GetIgnoreList) · [English](EN-API-UO-GetIgnoreList) · [Deutsch](DE-API-UO-GetIgnoreList) · [Français](FR-API-UO-GetIgnoreList) · [Italiano](IT-API-UO-GetIgnoreList) · [Español](ES-API-UO-GetIgnoreList) · [繁體中文](ZH-TW-API-UO-GetIgnoreList) · [日本語](JA-API-UO-GetIgnoreList) · [한국어](KO-API-UO-GetIgnoreList)

# UO.GetIgnoreList

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetIgnoreList();
```

Mostra lo specifico ID aggiunto al filtro serial tramite Ignore. Aiuta a verificare quali elementi sono già stati elaborati e sono esclusi dalla ricerca. Le regole denominate type/hue da AddIgnoreList non sono incluse in questo array.

## Parametri

Non ci sono parametri.

## Valore restituito

Array<int> - serial dall'elenco Ignore in ordine crescente di ID numerico. Array vuoto quando l'elenco è vuoto. ID potrebbe non esistere più al mondo; Queste sono regole di ricerca, non un elenco di elementi visibili.

## Comportamento

- Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.
- Array - array con indici a partire da 0. Salvalo in var, controlla ArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.
- Nel client, l'insieme appartiene allo stato generale degli script del profilo. L'array è una copia: IgnoreOff(serial) cancella un'eccezione, IgnoreReset cancella tutto serial. Non disabilitano le regole selezionate type/hue; richiedono SelectIgnoreList, DeleteIgnoreList o ClearIgnoreList. GetContent/GetEquipment e GetWorldItems senza argomenti non applicano questo filtro da soli.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Ottieni la dimensione dell'elenco: script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono parametri; viene letta un'istantanea delle ovvie eccezioni serial. Un array vuoto non significa che mancano le regole denominate type/hue.
- Lunghezza - numero di record/ID. Questo non è l'importo dell'importo in pile. L'elenco vuoto dà 0.

```csharp
var items = UO.GetIgnoreList();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Attraversa tutto trovato ID - funzione script

**Parametri e flusso di esecuzione:**

- Non ci sono parametri; viene letta un'istantanea delle ovvie eccezioni serial. Un array vuoto non significa che mancano le regole denominate type/hue.
- elementi[i] — numerico serial. Hex viene utilizzato solo per l'output. Il ciclo non accede all'ultimo indice.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetIgnoreList();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Controlla il primo record prima di leggere - Classe di script

**Parametri e flusso di esecuzione:**

- Non ci sono parametri; viene letta un'istantanea delle ovvie eccezioni serial. Un array vuoto non significa che mancano le regole denominate type/hue.
- Vengono controllate due cose diverse: il record nell'istantanea e l'esistenza dell'oggetto adesso. L'ordine senza una cernita esplicita non significa vicinanza.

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
        var items = UO.GetIgnoreList();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
