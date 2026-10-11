[Українська](API-UO-GetTileXYM) · [Русский](RU-API-UO-GetTileXYM) · [English](EN-API-UO-GetTileXYM) · [Deutsch](DE-API-UO-GetTileXYM) · [Français](FR-API-UO-GetTileXYM) · [Italiano](IT-API-UO-GetTileXYM) · [Español](ES-API-UO-GetTileXYM) · [繁體中文](ZH-TW-API-UO-GetTileXYM) · [日本語](JA-API-UO-GetTileXYM) · [한국어](KO-API-UO-GetTileXYM)

# UO.GetTileXYM

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetTileXYM(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Legge il graphic ID abbinato dalla catena di oggetti della cella della scheda di gioco attualmente caricata.

## Parametri

- `x` — Coordinata X celle, int.
- `y` — Coordinata Y celle, int.
- `map` — Numero della carta; deve corrispondere a World.MapIndex e World.Map deve esistere.
- `tileStart` — Bordo grafico inferiore abilitato.
- `tileEnd` — Il bordo superiore incluso della grafica. L'intervallo inverso non viene riorganizzato e non produce corrispondenze.
- `uoPath` - Il parametro di compatibilità viene convertito in string, ma il bridge corrente non lo utilizza e non carica l'altra cartella di file UO.

## Valore restituito

Array int con quad piatti [graphic,x,y,z,graphic,x,y,z,...]. L'errore della mappa fornisce un array vuoto e un messaggio; anche nessuna corrispondenza dà come risultato un array vuoto.

## Comportamento

- Segue World.Map.GetTile(x,y).TNext e controlla tileStart<=Graphic<=tileEnd. I tipi di oggetto non vengono filtrati separatamente: è una catena di celle, non solo statica.
- Il comando legge la geometria caricata del client. I dati di un'altra mappa/faccettatura non sono caricati. Il parametro uoPath non viene utilizzato per scaricare file; il numero di voci è uguale alla lunghezza dell'array/4.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Tutti i grafici della cella corrente sono uno script diretto

**Parametri e flusso di esecuzione:**

- Ogni voce occupa quattro int.

```csharp
var tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,"");
UO.Print(Convert.ToString(ArrayLength(tiles)/4));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Stampa graphic e altezza - funzione script

**Parametri e flusso di esecuzione:**

- Gli indici i e i+3 corrispondono a graphic e z dello stesso record.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
    for (int i = (int)(0); i <= ArrayLength(tiles) - 1; i += (int)(4))
    {
        UO.Print(Convert.ToString(tiles[i]) + " " + Convert.ToString(tiles[i + 3]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Intervallo inverso: classe di script

**Parametri e flusso di esecuzione:**

- L'intervallo 100..99 non contiene alcun graphic e produce un array vuoto.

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
        var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 100, 99, "");
        UO.Print(Convert.ToString(ArrayLength(tiles)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
