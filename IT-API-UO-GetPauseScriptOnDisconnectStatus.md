[Українська](API-UO-GetPauseScriptOnDisconnectStatus) · [Русский](RU-API-UO-GetPauseScriptOnDisconnectStatus) · [English](EN-API-UO-GetPauseScriptOnDisconnectStatus) · [Deutsch](DE-API-UO-GetPauseScriptOnDisconnectStatus) · [Français](FR-API-UO-GetPauseScriptOnDisconnectStatus) · [Italiano](IT-API-UO-GetPauseScriptOnDisconnectStatus) · [Español](ES-API-UO-GetPauseScriptOnDisconnectStatus) · [繁體中文](ZH-TW-API-UO-GetPauseScriptOnDisconnectStatus) · [日本語](JA-API-UO-GetPauseScriptOnDisconnectStatus) · [한국어](KO-API-UO-GetPauseScriptOnDisconnectStatus)

# UO.GetPauseScriptOnDisconnectStatus

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetPauseScriptOnDisconnectStatus();
```

Legge l'impostazione di pausa dello script quando il gestore è disabilitato.

## Parametri

Non ci sono parametri.

## Valore restituito

int 1 — PauseScriptsOnDisconnect abilitato; 0 - disabilitato.

## Comportamento

- Legge il flag del manager, non la pausa corrente di un singolo script. La chiamata in sé non viene messa in pausa né riattivata.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Impostazioni di lettura: script diretto

**Parametri e flusso di esecuzione:**

- Il valore descrive l'impostazione del gestore.

```csharp
var enabled = UO.GetPauseScriptOnDisconnectStatus();
UO.Print(Convert.ToString(enabled));
```

### 2. Controllare separatamente la connessione - funzione script

**Parametri e flusso di esecuzione:**

- Il flag di configurazione e la connessione vengono letti in modo indipendente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var pauseOnDisconnect = UO.GetPauseScriptOnDisconnectStatus();
    var online = UO.Connected();
    UO.Print(Convert.ToString(pauseOnDisconnect) + " " + Convert.ToString(online));
    return null;
}
```

### 3. Salva valore: classe di script

**Parametri e flusso di esecuzione:**

- La variabile contiene un'istantanea dell'impostazione al momento della lettura.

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
        var saved = UO.GetPauseScriptOnDisconnectStatus();
        await Delay(100);
        UO.Print(Convert.ToString(saved));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
