[Українська](API-UO-GetTileHeight) · [Русский](RU-API-UO-GetTileHeight) · [English](EN-API-UO-GetTileHeight) · [Deutsch](DE-API-UO-GetTileHeight) · [Français](FR-API-UO-GetTileHeight) · [Italiano](IT-API-UO-GetTileHeight) · [Español](ES-API-UO-GetTileHeight) · [繁體中文](ZH-TW-API-UO-GetTileHeight) · [日本語](JA-API-UO-GetTileHeight) · [한국어](KO-API-UO-GetTileHeight)

# UO.GetTileHeight

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.GetTileHeight(object? arg0, object? arg1);
```

Legge l'altezza graphic dalla voce Tiledata.

## Parametri

- `group` - 0 - tavolato fondiario; 1 — tabella di graphic statico. L'implementazione considera qualsiasi gruppo non nullo come una seconda tabella; utilizzare 0 o 1.
- `tileId` — Voci grafiche/type nei Tiledata, solitamente l'intero 0…65535. Questo non è il serial di un oggetto o un indice di statica all'interno di una cella.

## Valore restituito

int è l'altezza dell'immagine in unità Z da Tiledata. Questa è la dimensione dell'altezza dell'immagine, non la coordinata mondiale della sua base Z. Per terra, voce mancante o altezza zero, viene restituito 0. L'altezza di per sé non dimostra la capacità di attraversare il paese.

## Comportamento

- Questo comando legge la voce di riferimento graphic; le coordinate del mondo non sono necessarie. group=0 e group=1 selezionano tabelle diverse anche se tileId è la stessa.
- La proprietà viene letta dai dati graphic, non dallo stato corrente di un particolare elemento.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Leggi la proprietà della statica nota graphic - script diretto

**Parametri e flusso di esecuzione:**

- group=1 seleziona i dati piastrellati statici; tileId=0x0CCA - graphic albero.
- valore contiene il risultato descritto nella sezione Resi; il suo significato non coincide con serial.

```csharp
var value = UO.GetTileHeight(1, 0x0CCA);
UO.Print("Tiledata height: " + Convert.ToString(value));
```

### 2. Leggi la proprietà graphic di un oggetto trovato - funzione script

**Parametri e flusso di esecuzione:**

- FindType restituisce serial. GetType lo trasforma in numerico graphic.
- group=1 viene utilizzato per gli elementi; in tileId viene trasmesso graphic, non item.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileHeight(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Leggi le proprietà del terreno nella classe personaggio - scenario

**Parametri e flusso di esecuzione:**

- I primi due argomenti GetLandscapeTile sono il mondo attuale X/Y; la terza è la mappa attuale.
- land[0] contiene graphic terre. group=0 seleziona i dati delle tessere del terreno. Per GetTileLayer/GetTileHeight il terreno dà 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileHeight(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
