[Українська](API-UO-RemoveFigure) · [Русский](RU-API-UO-RemoveFigure) · [English](EN-API-UO-RemoveFigure) · [Deutsch](DE-API-UO-RemoveFigure) · [Français](FR-API-UO-RemoveFigure) · [Italiano](IT-API-UO-RemoveFigure) · [Español](ES-API-UO-RemoveFigure) · [繁體中文](ZH-TW-API-UO-RemoveFigure) · [日本語](JA-API-UO-RemoveFigure) · [한국어](KO-API-UO-RemoveFigure)

# UO.RemoveFigure

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.RemoveFigure(object? arg0);
```

Elimina una figura sulla mappa locale tramite il suo ID.

## Parametri

- `FigureID` - int ID, restituito AddFigure. Questo non è un oggetto serial e nemmeno un gump ID.

## Valore restituito

int — il risultato di bridge.RemoveMapFigure: 1/0 dalla presenza di una figura rimossa. La voce runtime viene cancellata indipendentemente dal risultato del bridge.

## Comportamento

- Prima chiama bridge.RemoveMapFigure, quindi state.MapFigures.Remove(id), quindi restituisce il risultato del bridge. Sconosciuto ID non crea una forma né attiva un'azione del server.
- La figura locale della mappa non è un oggetto del mondo. Altre forme e geometrie del server non cambiano.
- WorldMapGump memorizza le immagini nel dizionario statico del processo. Gli script/chat/macro regolari di un mondo/profilo utilizzano un comune GetPersistentState e un contatore ID; I processi dei singoli manager non condividono i disegni. World.Clear/YokoScripts.Clear e lo stato di caricamento del profilo non cancellano o ripristinano questo dizionario (il caricatore ripristina solo UserStatics). Pertanto, i disegni possono sopravvivere a un cambiamento del mondo/profilo nello stesso processo, tenendo conto di worldNum; il nuovo stato può enfatizzare nuovamente un disegno ID già esistente. ClearFigures cancella esplicitamente i disegni e i record dello stato attuale. Successo: scrittura/eliminazione dei dati, non prova della visualizzazione.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Elimina una figura sulla mappa locale tramite il suo ID.

```csharp
UO.Print(UO.RemoveFigure(1));
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Prima chiama bridge.RemoveMapFigure, quindi state.MapFigures.Remove(id), quindi restituisce il risultato del bridge. Sconosciuto ID non crea una forma né attiva un'azione del server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.RemoveFigure(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- La figura locale della mappa non è un oggetto del mondo. Altre forme e geometrie del server non cambiano.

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
        var id = 1;
        var first = UO.RemoveFigure(id);
        var second = UO.RemoveFigure(id);
        UO.Print(Convert.ToString(first) + " " + Convert.ToString(second));
        return null;
    }
}
```
