[Українська](API-UO-GetMapCell) · [Русский](RU-API-UO-GetMapCell) · [English](EN-API-UO-GetMapCell) · [Deutsch](DE-API-UO-GetMapCell) · [Français](FR-API-UO-GetMapCell) · [Italiano](IT-API-UO-GetMapCell) · [Español](ES-API-UO-GetMapCell) · [繁體中文](ZH-TW-API-UO-GetMapCell) · [日本語](JA-API-UO-GetMapCell) · [한국어](KO-API-UO-GetMapCell)

# UO.GetMapCell

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetMapCell(object? arg0, object? arg1, object? arg2);
```

Legge graphic, bandiere di altezza e terra in un quadrato della mappa.

## Parametri

- `X` — Coordinata mondiale X della cella della mappa corrente, non la posizione nel gump.
- `Y` — Coordinata Y del mondo della cella della mappa corrente.
- `WorldNum` — Numero della carta/sfaccettatura; utilizzare UO.WorldNum(). Viene letta solo la carta attualmente caricata.

## Valore restituito

Matrice di tre int: [0] graphic/type terre, [1] mondo Z basi terra, [2] minori 32 bit di flag di Tiledata. Una cella inaccessibile o un'altra carta risulta in una matrice vuota. Questo non è un record serial, bool o Pascal; non utilizzare i campi .Tile/.Z. Per il numero di campi, chiamare ArrayLength(cella).

## Comportamento

- Il comando legge la mappa locale e non attiva il movimento o il bersaglio. Una cella fuori dalla dimensione della mappa non viene sostituita da una cella in una colonna adiacente.
- L'altezza di Z, graphic/type, il colore di hue, le bandiere e il livello dell'equipaggiamento hanno significati diversi. Null graphic o Z=0 possono essere dati validi; controlla il modulo dei risultati.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Leggi il terreno sotto il personaggio: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- X/Y vengono presi da self, WorldNum è la carta corrente. cella memorizza tutti i campi di una chiamata.
- Gli indici iniziano con 0. cell[1] è l'altezza, non è un segno di una ricerca riuscita; un array vuoto viene controllato prima dell'indicizzazione.

```csharp
var cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(cell) == 3))
{
    UO.Print("Type: " + Convert.ToString(cell[0]));
    UO.Print("Land Z: " + Convert.ToString(cell[1]));
    UO.Print("Flags: " + Convert.ToString(cell[2]));
}
else
{
    UO.Print("Map cell unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Confronta due celle adiacenti: funzione dello script

**Parametri e flusso di esecuzione:**

- La seconda chiamata legge la casella ad est, entrambi utilizzando la stessa carta.
- La differenza di altezza dal suolo non dimostra la percorribilità: muri, statica e altri oggetti vengono controllati separatamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var here = UO.GetMapCell(x, y, map);
    var east = UO.GetMapCell(x + 1, y, map);
    if (Truth(ArrayLength(here) == 3) && Truth(ArrayLength(east) == 3))
    {
        UO.Print("Land difference: " + Convert.ToString(east[1] - here[1]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Confronta la base terrestre con la superficie media - Classe di script

**Parametri e flusso di esecuzione:**

- GetMapCell legge Land.Z; GetSurfaceZ legge Land.AverageZ.
- Entrambi i valori sono altezza. Su terreni in pendenza possono variare; Questa non è l'altezza del pavimento della casa.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var cell = UO.GetMapCell(x, y, map);
        if (Truth(ArrayLength(cell) == 3))
        {
            var average = UO.GetSurfaceZ(x, y, map);
            UO.Print("Base: " + Convert.ToString(cell[1]) + ", average: " + Convert.ToString(average));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
