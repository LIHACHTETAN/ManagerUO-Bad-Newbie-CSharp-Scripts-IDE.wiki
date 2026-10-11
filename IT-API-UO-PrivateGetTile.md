[Українська](API-UO-PrivateGetTile) · [Русский](RU-API-UO-PrivateGetTile) · [English](EN-API-UO-PrivateGetTile) · [Deutsch](DE-API-UO-PrivateGetTile) · [Français](FR-API-UO-PrivateGetTile) · [Italiano](IT-API-UO-PrivateGetTile) · [Español](ES-API-UO-PrivateGetTile) · [繁體中文](ZH-TW-API-UO-PrivateGetTile) · [日本語](JA-API-UO-PrivateGetTile) · [한국어](KO-API-UO-PrivateGetTile)

# UO.PrivateGetTile

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.PrivateGetTile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Cerca il primo graphic nell'intervallo specificato nella cella locale.

## Parametri

- `x` — coordinate mondiali int della mappa corrente.
- `y` — coordinate mondiali int della mappa corrente.
- `unknown` — Il parametro legacy int è conservato nella sintassi, ma il bridge non lo utilizza.
- `minTile` - int confini inclusivi graphic. L'ordine non cambia automaticamente; minTile>maxTile non corrisponde.
- `maxTile` - int confini inclusivi graphic. L'ordine non cambia automaticamente; minTile>maxTile non corrisponde.

## Valore restituito

string "0xXXXX" del primo graphic corrispondente; "0x0000" - nessuna corrispondenza o mappa non caricata. Anche il reale graphic=0 ha questa rappresentazione.

## Comportamento

- PrivateGetTile attraversa la catena TNext di tutti gli oggetti cella nell'ordine della mappa e confronta graphic>=minTile && graphic<=maxTile. Solo Statico non filtra e non tiene conto di hue/altezza.
- Nessuna richiesta Pathfinder/server. Per una geometria strutturata precisa, utilizzare GetWorldCell/ReadStaticsXY. La guardia di una carta mancante restituisce la precedente sentinella di non corrispondenza.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Cerca il primo graphic nell'intervallo specificato nella cella locale.

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- PrivateGetTile attraversa la catena TNext di tutti gli oggetti cella nell'ordine della mappa e confronta graphic>=minTile && graphic<=maxTile. Solo Statico non filtra e non tiene conto di hue/altezza.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Nessuna richiesta Pathfinder/server. Per una geometria strutturata precisa, utilizzare GetWorldCell/ReadStaticsXY. La guardia di una carta mancante restituisce la precedente sentinella di non corrispondenza.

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
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
