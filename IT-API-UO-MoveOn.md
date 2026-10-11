[Українська](API-UO-MoveOn) · [Русский](RU-API-UO-MoveOn) · [English](EN-API-UO-MoveOn) · [Deutsch](DE-API-UO-MoveOn) · [Français](FR-API-UO-MoveOn) · [Italiano](IT-API-UO-MoveOn) · [Español](ES-API-UO-MoveOn) · [繁體中文](ZH-TW-API-UO-MoveOn) · [日本語](JA-API-UO-MoveOn) · [한국어](KO-API-UO-MoveOn)

# UO.MoveOn

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.MoveOn();
```

Abilita i passaggi chiave PMove compatibili.

## Parametri

Non ci sono parametri.

## Valore restituito

void - nessun valore restituito. Chiama su una linea separata; non è true/false o il numero di passi.

## Comportamento

- Modifica il flag MoveEnabled nello stato di runtime. Questo non è un blocco caratteri universale: NewMoveXY, MoveXYZ, Step e mouse non sono controllati da questo flag.
- MoveOff non arresta un Pathfinder già in esecuzione; richiede MoverStop.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Modifica risoluzione passaggio chiave - Script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti.
- Il flag PMove viene modificato, senza alcun valore restituito.

```csharp
UO.MoveOn();
```

### 2. Consenti esplicitamente la successiva funzione script PMove

**Parametri e flusso di esecuzione:**

- MoveOn abilita i passaggi chiave prima di PMove; MoveOff si spegne dopo il normale completamento.
- Questi sono comandi sequenziali; un flag disabilitato non significa un arresto di emergenza per tutte le procedure.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveOn();
    UO.PMove(UO.GetX() + 1, UO.GetY());
    UO.MoveOff();
    return null;
}
```

### 3. Ripristina lo spostamento della chiave prima di PMove - Classe di script

**Parametri e flusso di esecuzione:**

- MoveOn abilita i passaggi chiave PMove compatibili e non restituisce un valore. Il risultato del movimento viene controllato tramite coordinate; MoveOn non controlla tutte le modalità di movimento.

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
        UO.MoveOn();
        int destinationX = UO.GetX() + 1;
        int destinationY = UO.GetY();
        UO.PMove(destinationX, destinationY);
        UO.Print($"Reached requested tile: {UO.GetX() == destinationX && UO.GetY() == destinationY}");
        return null;
    }
}
```
