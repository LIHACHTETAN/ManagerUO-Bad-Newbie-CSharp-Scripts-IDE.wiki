[Українська](API-UO-IsMineTile) · [Русский](RU-API-UO-IsMineTile) · [English](EN-API-UO-IsMineTile) · [Deutsch](DE-API-UO-IsMineTile) · [Français](FR-API-UO-IsMineTile) · [Italiano](IT-API-UO-IsMineTile) · [Español](ES-API-UO-IsMineTile) · [繁體中文](ZH-TW-API-UO-IsMineTile) · [日本語](JA-API-UO-IsMineTile) · [한국어](KO-API-UO-IsMineTile)

# UO.IsMineTile

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.IsMineTile(object? arg0, object? arg1);
```

Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.

## Parametri

- `x` — int X celle della carta corrente; coordinata mondiale, non un pixel dello schermo.
- `y` — int Y celle della carta corrente; coordinata mondiale, non un pixel dello schermo.

## Valore restituito

Flag numerico int: 1 — è stato trovato un oggetto corrispondente alla condizione; 0 - non esiste un oggetto del genere oppure la cella/carta è inaccessibile.

## Comportamento

- AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsMineTile: Statico/Multi con StaticFilters.IsRock o un nome contenente grotta, montagna o roccia, senza distinzione tra maiuscole e minuscole.
- Il controllo descrive i dati/filtri locali. Non promette la disponibilità di una risorsa estratta, la capacità di attraversare il paese, un raggio d'azione o l'autorizzazione del server per l'estrazione mineraria.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.

```csharp
UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()));
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsMineTile: Statico/Multi con StaticFilters.IsRock o un nome contenente grotta, montagna o roccia, senza distinzione tra maiuscole e minuscole.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsMineTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il controllo descrive i dati/filtri locali. Non promette la disponibilità di una risorsa estratta, la capacità di attraversare il paese, un raggio d'azione o l'autorizzazione del server per l'estrazione mineraria.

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
        var before = UO.IsMineTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsMineTile(x, y));
        return null;
    }
}
```
