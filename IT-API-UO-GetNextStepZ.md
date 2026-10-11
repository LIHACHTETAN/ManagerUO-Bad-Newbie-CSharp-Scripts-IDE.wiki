[Українська](API-UO-GetNextStepZ) · [Русский](RU-API-UO-GetNextStepZ) · [English](EN-API-UO-GetNextStepZ) · [Deutsch](DE-API-UO-GetNextStepZ) · [Français](FR-API-UO-GetNextStepZ) · [Italiano](IT-API-UO-GetNextStepZ) · [Español](ES-API-UO-GetNextStepZ) · [繁體中文](ZH-TW-API-UO-GetNextStepZ) · [日本語](JA-API-UO-GetNextStepZ) · [한국어](KO-API-UO-GetNextStepZ)

# UO.GetNextStepZ

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.GetNextStepZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Calcola l'altezza stimata del passo successivo nella direzione specificata.

## Parametri

- `CurrX` - Mondo iniziale X, solitamente UO.GetX().
- `CurrY` - Mondo iniziale Y, solitamente UO.GetY().
- `DestX` — destinazione X. Per controllare un passaggio specifico, supera la cella adiacente.
- `DestY` — destinazione Y; insieme a DestX, imposta la direzione di un passo, anziché l'intero percorso.
- `WorldNum` — Numero della carta/sfaccettatura; utilizzare UO.WorldNum(). Viene letta solo la carta attualmente caricata.
- `CurrZ` - Altezza iniziale Z, solitamente UO.GetZ(); il calcolo geometrico utilizza l'intervallo -128..127.

## Valore restituito

int: Z calcolata del passaggio successivo; 0 e i numeri negativi sono altezze valide. Quando un personaggio o un'altra carta 0 è disabilitato. Il metodo restituisce la componente Z del controllo anche se fallisce; il numero in sé non è una conferma del passaggio. Per bandiera e altezza insieme, usa IsWorldCellPassable e leggi [0]/[1].

## Comportamento

- Il comando legge la mappa locale e non attiva il movimento o il bersaglio. Una cella fuori dalla dimensione della mappa non viene sostituita da una cella in una colonna adiacente.
- L'altezza di Z, graphic/type, il colore di hue, le bandiere e il livello dell'equipaggiamento hanno significati diversi. Null graphic o Z=0 possono essere dati validi; controlla il modulo dei risultati.
- Il calcolo non fa un passo e non apre la porta. Controlla la geometria locale; il servitore può rifiutare il movimento effettivo. Se il bridge non restituisce Z, viene utilizzato CurrZ.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Scopri l'altezza stimata del gradino orientale - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Sei parametri: originale X/Y, adiacente X/Y, mappa e originale Z. nextZ è l'altezza, non true/false.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
UO.Print("Candidate Z: " + Convert.ToString(nextZ));
```

### 2. Viaggio separato dall'altitudine reale 0 - funzione script

**Parametri e flusso di esecuzione:**

- La chiamata viene effettuata solo quando esiste una connessione nota. Tra il controllo e la lettura la connessione potrebbe perdersi; Z=0 non è ancora un codice di successo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(Truth(UO.Connected()) == true))
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ());
        UO.Print("South candidate Z: " + Convert.ToString(z));
    }
    else
    {
        UO.Print("Character disconnected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Controlla il passaggio successivo dall'altezza corrente: classe di script

**Parametri e flusso di esecuzione:**

- Le coordinate delle celle sorgente e bersaglio vengono trasmesse separatamente. Il risultato è l'altezza prevista, anche con ostruzione; la pass flag fornisce separatamente IsWorldCellPassable.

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
        int z = UO.GetZ();
        int nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
        UO.Print($"Current height: {z}; next-step result: {nextZ}");
        return null;
    }
}
```
