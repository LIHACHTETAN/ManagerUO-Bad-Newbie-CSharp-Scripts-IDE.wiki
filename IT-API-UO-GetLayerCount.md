[Українська](API-UO-GetLayerCount) · [Русский](RU-API-UO-GetLayerCount) · [English](EN-API-UO-GetLayerCount) · [Deutsch](DE-API-UO-GetLayerCount) · [Français](FR-API-UO-GetLayerCount) · [Italiano](IT-API-UO-GetLayerCount) · [Español](ES-API-UO-GetLayerCount) · [繁體中文](ZH-TW-API-UO-GetLayerCount) · [日本語](JA-API-UO-GetLayerCount) · [한국어](KO-API-UO-GetLayerCount)

# UO.GetLayerCount

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetLayerCount(object? arg0, object? arg1, object? arg2);
```

Conta i record di geometria non terrestre in una cella.

## Parametri

- `X` — Coordinata mondiale X della cella della mappa corrente, non la posizione nel gump.
- `Y` — Coordinata Y del mondo della cella della mappa corrente.
- `WorldNum` — Numero della carta/sfaccettatura; utilizzare UO.WorldNum(). Viene letta solo la carta attualmente caricata.

## Valore restituito

int — numero di triple graphic/Z/hue ricevute da GetStaticTiles. Nel client attuale vengono presi in considerazione Static, Multi e Item: più record della stessa altezza vengono conteggiati separatamente. Una casella vuota/un'altra carta dà 0. Questo non è il numero del livello dell'attrezzatura, il numero di piani, il numero di altezze univoche o bool.

## Comportamento

- Il comando legge la mappa locale e non attiva il movimento o il bersaglio. Una cella fuori dalla dimensione della mappa non viene sostituita da una cella in una colonna adiacente.
- L'altezza di Z, graphic/type, il colore di hue, le bandiere e il livello dell'equipaggiamento hanno significati diversi. Null graphic o Z=0 possono essere dati validi; controlla il modulo dei risultati.
- La composizione corrisponde a ReadStaticsXY, non GetLayer o ObjAtLayer. Questo client include articoli dinamici e parti multiple.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Contare i record sotto un carattere - script diretto

**Parametri e flusso di esecuzione:**

- conteggio: numero di record di cella; 1 significa una voce, non un successo logico.

```csharp
var count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print("Tile records: " + Convert.ToString(count));
```

### 2. Controlla la cella adiacente - funzione script

**Parametri e flusso di esecuzione:**

- L'assenza di registrazioni non prova il passaggio di terra. Anche la presenza di una registrazione non prova che si tratti di un muro.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var count = UO.GetLayerCount(x, y, UO.WorldNum());
    if (Truth(count > 0))
    {
        UO.Print("Non-land geometry exists: " + Convert.ToString(count));
    }
    else
    {
        UO.Print("No loaded non-land records");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Confronta il contenuto di due livelli di mappa: classe di script

**Parametri e flusso di esecuzione:**

- Vengono controllate le celle attuali e quelle vicine nello stesso mondo. Il numero di strati non è la loro altezza o graphic.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int world = UO.WorldNum();
        int land = UO.GetLayerCount(x, y, world);
        int nearby = UO.GetLayerCount(x + 1, y, world);
        UO.Print($"Layers here: {land}; adjacent tile: {nearby}");
        return null;
    }
}
```
