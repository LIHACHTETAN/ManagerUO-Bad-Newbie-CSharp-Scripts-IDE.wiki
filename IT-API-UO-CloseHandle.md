[Українська](API-UO-CloseHandle) · [Русский](RU-API-UO-CloseHandle) · [English](EN-API-UO-CloseHandle) · [Deutsch](DE-API-UO-CloseHandle) · [Français](FR-API-UO-CloseHandle) · [Italiano](IT-API-UO-CloseHandle) · [Español](ES-API-UO-CloseHandle) · [繁體中文](ZH-TW-API-UO-CloseHandle) · [日本語](JA-API-UO-CloseHandle) · [한국어](KO-API-UO-CloseHandle)

# UO.CloseHandle

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.CloseHandle();
```

Richiede all'applicazione client corrente di uscire tramite Client.Game.Exit.

## Parametri

Non ci sono parametri.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- CloseUO viene inviato allo stesso bridge.CloseHandle. L'uscita viene eseguita nel thread del gioco; se manca Client.Game, non viene eseguita alcuna azione. Il comando non è l'arresto di un gump separato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Termina client - Script diretto

**Parametri e flusso di esecuzione:**

- La chiamata richiede la chiusura dell'applicazione client.

```csharp
UO.CloseHandle();
```

### 2. Condizione di terminazione esplicita - funzione dello script

**Parametri e flusso di esecuzione:**

- L'esempio mostra una condizione controllata; il valore 0 mantiene il client aperto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Procedura di completamento - Classe di script

**Parametri e flusso di esecuzione:**

- Un helper completamente dichiarato consente l'abilitazione esplicita dell'uscita.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseHandle();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
