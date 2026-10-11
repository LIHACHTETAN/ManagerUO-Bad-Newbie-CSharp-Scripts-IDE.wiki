[Українська](API-UO-GetScriptsCount) · [Русский](RU-API-UO-GetScriptsCount) · [English](EN-API-UO-GetScriptsCount) · [Deutsch](DE-API-UO-GetScriptsCount) · [Français](FR-API-UO-GetScriptsCount) · [Italiano](IT-API-UO-GetScriptsCount) · [Español](ES-API-UO-GetScriptsCount) · [繁體中文](ZH-TW-API-UO-GetScriptsCount) · [日本語](JA-API-UO-GetScriptsCount) · [한국어](KO-API-UO-GetScriptsCount)

# UO.GetScriptsCount

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.GetScriptsCount();
```

Conta le esecuzioni attive in questo client.

## Parametri

Non ci sono parametri.

## Valore restituito

int >= 0: numero di esecuzioni attive, comprese quelle in pausa. Questa è una quantità, non un bool o un indice di script.

## Comportamento

- Vengono presi in considerazione i lanci in corso e quelli in pausa; sono esclusi quelli completati e che hanno ricevuto richiesta di cancellazione. Uno script in esecuzione solitamente tiene conto di se stesso. Il semplice caricamento della scheda IDE non è considerato un lancio.
- Gli indici sono le posizioni correnti nell'ordine di avvio. L'avvio/l'arresto degli script può spostare le posizioni. Chiamate diverse non formano un'istantanea atomica comune; rileggere l'elenco prima del successivo comando di controllo.
- GetScriptsList fornisce gli indici, GetScriptsCount la quantità, GetScriptState il codice dei tre stati. Non sostituire l'uno con l'altro né trattare qualsiasi risultato diverso da zero come il valore di true.
- Non ci sono argomenti. Il conteggio non ordina l'elenco e non modifica lo stato delle esecuzioni.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Prima chiamata e risultato: script diretto

**Parametri e flusso di esecuzione:**

- Esegui lo script C# fornito. Il numero 0, dove viene passato, denota l'indice; le parentesi vuote non significano argomenti. Il testo Print è solo un messaggio di esempio.
- Non ci sono argomenti. Il conteggio non ordina l'elenco e non modifica lo stato delle esecuzioni.
- int >= 0: numero di esecuzioni attive, comprese quelle in pausa. Questa è una quantità, non un bool o un indice di script.

```csharp
var count = UO.GetScriptsCount();
UO.Print(Convert.ToString(count));
```

### 2. Utilizzare in un ciclo o in una condizione: funzione dello script

**Parametri e flusso di esecuzione:**

- This is a specific example of command sharing. Array indexing starts from zero; Please check the length before handling. UO.Wait(250), dove viene utilizzato, attende 250 millisecondi.
- Non ci sono argomenti. Il conteggio non ordina l'elenco e non modifica lo stato delle esecuzioni.
- int >= 0: numero di esecuzioni attive, comprese quelle in pausa. Questa è una quantità, non un bool o un indice di script.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetScriptsCount();
    await Delay(250);
    var after = UO.GetScriptsCount();
    UO.Print(Convert.ToString(after - before));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Sotto Main c'è l'intera funzione. I suoi parametri e il risultato sono spiegati separatamente dal comando API che richiama.
- HasOtherScripts confronta il conteggio con 1: lo script chiamante occupa tipicamente una voce. A differenza di GetScriptsCount, la funzione helper restituisce true/false.
- int >= 0: numero di esecuzioni attive, comprese quelle in pausa. Questa è una quantità, non un bool o un indice di script.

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
        if (Truth(HasOtherScripts()))
        {
            UO.Print("Other executions are active");
        }
        else
        {
            UO.Print("No other active executions");
        }

        return null;
    }

    dynamic HasOtherScripts()
    {
        var count = UO.GetScriptsCount();
        return count > 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
