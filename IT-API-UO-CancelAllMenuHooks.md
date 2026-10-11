[Українська](API-UO-CancelAllMenuHooks) · [Русский](RU-API-UO-CancelAllMenuHooks) · [English](EN-API-UO-CancelAllMenuHooks) · [Deutsch](DE-API-UO-CancelAllMenuHooks) · [Français](FR-API-UO-CancelAllMenuHooks) · [Italiano](IT-API-UO-CancelAllMenuHooks) · [Español](ES-API-UO-CancelAllMenuHooks) · [繁體中文](ZH-TW-API-UO-CancelAllMenuHooks) · [日本語](JA-API-UO-CancelAllMenuHooks) · [한국어](KO-API-UO-CancelAllMenuHooks)

# UO.CancelAllMenuHooks

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.CancelAllMenuHooks();
```

Rimuove tutti gli hook automatici registrati dai vecchi menu del server client.

## Parametri

Non ci sono parametri.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- Chiama il direttore ClearMenuHooks. Le regole di selezione singole e persistenti vengono rimosse, incluse AutoMenu e WaitMenu. Questo comando non chiude i menu già aperti; CloseMenu viene utilizzato per questo.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Rimuovi tutti gli hook: script diretto

**Parametri e flusso di esecuzione:**

- La rimozione si applica all'intero set di hook del menu client.

```csharp
UO.CancelAllMenuHooks();
```

### 2. Limita l'azione AutoMenu - funzione script

**Parametri e flusso di esecuzione:**

- Il gancio viene immediatamente rimosso; i menu abbinati futuri non verranno più selezionati automaticamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelAllMenuHooks();
    return null;
}
```

### 3. Interrompi la selezione automatica e chiudi il menu - classe di script

**Parametri e flusso di esecuzione:**

- Il primo comando rimuove gli hook; il secondo cancella separatamente i vecchi menù aperti.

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
        UO.CancelAllMenuHooks();
        UO.CloseMenu();
        return null;
    }
}
```
