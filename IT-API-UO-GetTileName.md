[Українська](API-UO-GetTileName) · [Русский](RU-API-UO-GetTileName) · [English](EN-API-UO-GetTileName) · [Deutsch](DE-API-UO-GetTileName) · [Français](FR-API-UO-GetTileName) · [Italiano](IT-API-UO-GetTileName) · [Español](ES-API-UO-GetTileName) · [繁體中文](ZH-TW-API-UO-GetTileName) · [日本語](JA-API-UO-GetTileName) · [한국어](KO-API-UO-GetTileName)

# UO.GetTileName

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.GetTileName(object? arg0, object? arg1);
```

Legge il nome graphic dalla voce Tiledata.

## Parametri

- `group` - 0 - tavolato fondiario; 1 — tabella di graphic statico. L'implementazione considera qualsiasi gruppo non nullo come una seconda tabella; utilizzare 0 o 1.
- `tileId` — Voci grafiche/type nei Tiledata, solitamente l'intero 0…65535. Questo non è il serial di un oggetto o un indice di statica all'interno di una cella.

## Valore restituito

string - nome dai file Tiledata del gioco. Una stringa vuota significa un nome vuoto o un tileId non valido. Il nome è preso dalle risorse del gioco e non viene tradotto automaticamente nella lingua dell'interfaccia IDE. Questo non è il nome di un elemento specifico dal server.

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
var value = UO.GetTileName(1, 0x0CCA);
if (Truth(value != ""))
{
    UO.Print(value);
}
else
{
    UO.Print("No tiledata name");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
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
        var value = UO.GetTileName(1, graphic);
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
            var value = UO.GetTileName(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
