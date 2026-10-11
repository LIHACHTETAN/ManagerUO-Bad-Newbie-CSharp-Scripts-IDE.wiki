[Українська](API-UO-Dist) · [Русский](RU-API-UO-Dist) · [English](EN-API-UO-Dist) · [Deutsch](DE-API-UO-Dist) · [Français](FR-API-UO-Dist) · [Italiano](IT-API-UO-Dist) · [Español](ES-API-UO-Dist) · [繁體中文](ZH-TW-API-UO-Dist) · [日本語](JA-API-UO-Dist) · [한국어](KO-API-UO-Dist)

# UO.Dist

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.Dist(object? arg0, object? arg1, object? arg2, object? arg3);
```

Calcola la distanza in celle tra due punti del mondo: la maggiore delle differenze assolute tra X e Y.

## Parametri

- `Xfrom` — Coordinata X del punto iniziale.
- `Yfrom` — Coordinata Y del punto iniziale.
- `Xto` — La coordinata di assegnazione X.
- `Yto` — La coordinata di assegnazione Y.

## Valore restituito

int — distanza in celle, non negativa per coordinate valide. 0 significa lo stesso XY, 1 - una cella. Questa è una quantità, non un segno di successo. Una distanza di confronto separata <= 2 restituisce bool true o false; la distanza stessa rimane int.

## Comportamento

- Calcola solo le coordinate: nessun batch, nessuna attesa, nessun caricamento della mappa, nessun controllo degli ostacoli, nessuna Z, nessuna mappa del mondo. La squadra non cerca un percorso percorribile e non garantisce il raggiungimento dell'obiettivo. I punti devono appartenere allo stesso sistema di coordinate; evitare gli ostacoli può allungare il percorso.
- Sono necessari tutti e quattro i parametri. Invia le coordinate mondiali int nell'intervallo documentato 0..65535. object? nella firma indica un adattatore universale, non il ID dell'articolo. Questi comandi non hanno valori predefiniti, coordinate all'interno del baule, quinto Z e sovraccarico con un oggetto.
- Formula: Max(Abs(Xa-Xda), Abs(Ya-Yda)). Quando riorganizzi i punti, il risultato è lo stesso. Questa non è la distanza euclidea, non la somma delle differenze e non il numero di passi per aggirare un ostacolo.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Calcolo diretto - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Da (100,100) a (103,104): le differenze assolute sono 3 e 4, con un massimo di 4. Rendimenti principali int 4.
- int — distanza in celle, non negativa per coordinate valide. 0 significa lo stesso XY, 1 - una cella. Questa è una quantità, non un segno di successo. Una distanza di confronto separata <= 2 restituisce bool true o false; la distanza stessa rimane int.
- Formula: Max(Abs(Xa-Xda), Abs(Ya-Yda)). Quando riorganizzi i punti, il risultato è lo stesso. Questa non è la distanza euclidea, non la somma delle differenze e non il numero di passi per aggirare un ostacolo.

```csharp
return UO.Dist(100,100,103,104);
```

### 2. Controllare correttamente il risultato è una funzione dello script

**Parametri e flusso di esecuzione:**

- Da (100,100) a (101,99) la distanza è 1. Un confronto separato della distanza<=2 dà true=1. Principale restituisce "1:1": la prima unità è la distanza, la seconda è il risultato logico del confronto.
- int — distanza in celle, non negativa per coordinate valide. 0 significa lo stesso XY, 1 - una cella. Questa è una quantità, non un segno di successo. Una distanza di confronto separata <= 2 restituisce bool true o false; la distanza stessa rimane int.
- Formula: Max(Abs(Xa-Xda), Abs(Ya-Yda)). Quando riorganizzi i punti, il risultato è lo stesso. Questa non è la distanza euclidea, non la somma delle differenze e non il numero di passi per aggirare un ostacolo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.Dist(100, 100, 101, 99);
    var close = distance <= 2;
    return Convert.ToString(distance) + ":" + Convert.ToString(close);
    return null;
}
```

### 3. Analisi completa dello script: classe di script

**Parametri e flusso di esecuzione:**

- UO.Dist restituisce 4. RebuildTileDistance calcola le differenze tramite Abs, le confronta e restituisce quella più grande, così come 4. Il principale restituisce "4:4". L'assistente è mostrato completamente nell'esempio e non è un altro comando del motore.
- int — distanza in celle, non negativa per coordinate valide. 0 significa lo stesso XY, 1 - una cella. Questa è una quantità, non un segno di successo. Una distanza di confronto separata <= 2 restituisce bool true o false; la distanza stessa rimane int.
- Formula: Max(Abs(Xa-Xda), Abs(Ya-Yda)). Quando riorganizzi i punti, il risultato è lo stesso. Questa non è la distanza euclidea, non la somma delle differenze e non il numero di passi per aggirare un ostacolo.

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
        var actual = UO.Dist(100, 100, 103, 104);
        var rebuilt = RebuildTileDistance(100, 100, 103, 104);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildTileDistance(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Math.Abs(Xto - Xfrom);
        var dy = Math.Abs(Yto - Yfrom);
        if (Truth(dx > dy))
        {
            return dx;
        }

        return dy;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
