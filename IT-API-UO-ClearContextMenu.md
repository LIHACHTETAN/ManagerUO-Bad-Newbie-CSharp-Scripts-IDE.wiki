[Українська](API-UO-ClearContextMenu) · [Русский](RU-API-UO-ClearContextMenu) · [English](EN-API-UO-ClearContextMenu) · [Deutsch](DE-API-UO-ClearContextMenu) · [Français](FR-API-UO-ClearContextMenu) · [Italiano](IT-API-UO-ClearContextMenu) · [Español](ES-API-UO-ClearContextMenu) · [繁體中文](ZH-TW-API-UO-ClearContextMenu) · [日本語](JA-API-UO-ClearContextMenu) · [한국어](KO-API-UO-ClearContextMenu)

# UO.ClearContextMenu

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.ClearContextMenu();
```

Rimuove il modello di menu contestuale locale corrente.

## Parametri

Non ci sono parametri.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- Chiama Dispose su ServerMenus.Context se esiste un modello; dopo la richiesta successiva potrebbe apparire un nuovo menu del server. Questo non è CloseMenu.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Stato chiaro: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Rimuove il modello di menu contestuale locale corrente.

```csharp
UO.ClearContextMenu();
```

### 2. Cancella dopo l'installazione - funzione script

**Parametri e flusso di esecuzione:**

- Rimuovi il menu contestuale locale dopo aver letto l'istantanea.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var entries = UO.GetContextMenu();
    UO.ClearContextMenu();
    return null;
}
```

### 3. Rieliminazione: classe di script

**Parametri e flusso di esecuzione:**

- La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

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
        UO.ClearContextMenu();
        UO.ClearContextMenu();
        return null;
    }
}
```
