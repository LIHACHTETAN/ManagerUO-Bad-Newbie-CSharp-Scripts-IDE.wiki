[Українська](API-UO-GetScriptsList) · [Русский](RU-API-UO-GetScriptsList) · [English](EN-API-UO-GetScriptsList) · [Deutsch](DE-API-UO-GetScriptsList) · [Français](FR-API-UO-GetScriptsList) · [Italiano](IT-API-UO-GetScriptsList) · [Español](ES-API-UO-GetScriptsList) · [繁體中文](ZH-TW-API-UO-GetScriptsList) · [日本語](JA-API-UO-GetScriptsList) · [한국어](KO-API-UO-GetScriptsList)

# UO.GetScriptsList

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetScriptsList();
```

Restituisce gli indici degli script numerici correnti.

## Parametri

Non ci sono parametri.

## Valore restituito

Array di int: indici 0..N-1 o un array vuoto. Gli elementi sono numeri, non nomi o voci di testo.

## Comportamento

- Vengono presi in considerazione i lanci in corso e quelli in pausa; sono esclusi quelli completati e che hanno ricevuto richiesta di cancellazione. Uno script in esecuzione solitamente tiene conto di se stesso. Il semplice caricamento della scheda IDE non è considerato un lancio.
- Gli indici sono le posizioni correnti nell'ordine di avvio. L'avvio/l'arresto degli script può spostare le posizioni. Chiamate diverse non formano un'istantanea atomica comune; rileggere l'elenco prima del successivo comando di controllo.
- GetScriptsList fornisce gli indici, GetScriptsCount la quantità, GetScriptState il codice dei tre stati. Non sostituire l'uno con l'altro né trattare qualsiasi risultato diverso da zero come il valore di true.
- Non ci sono argomenti. Passa ogni numero al corrispondente getter del nome, percorso o stato. L'array risultante è uno snapshot separato; modificarlo non controlla gli script.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Prima chiamata e risultato: script diretto

**Parametri e flusso di esecuzione:**

- Esegui lo script C# fornito. Il numero 0, dove viene passato, denota l'indice; le parentesi vuote non significano argomenti. Il testo Print è solo un messaggio di esempio.
- Non ci sono argomenti. Passa ogni numero al corrispondente getter del nome, percorso o stato. L'array risultante è uno snapshot separato; modificarlo non controlla gli script.
- Array di int: indici 0..N-1 o un array vuoto. Gli elementi sono numeri, non nomi o voci di testo.

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

### 2. Utilizzare in un ciclo o in una condizione: funzione dello script

**Parametri e flusso di esecuzione:**

- This is a specific example of command sharing. Array indexing starts from zero; Please check the length before handling. UO.Wait(250), dove viene utilizzato, attende 250 millisecondi.
- Non ci sono argomenti. Passa ogni numero al corrispondente getter del nome, percorso o stato. L'array risultante è uno snapshot separato; modificarlo non controlla gli script.
- Array di int: indici 0..N-1 o un array vuoto. Gli elementi sono numeri, non nomi o voci di testo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var indices = UO.GetScriptsList();
    if (Truth(ArrayLength(indices) > 0))
    {
        var firstIndex = indices[0];
        UO.Print(UO.GetScriptPath(firstIndex));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Sotto Main c'è l'intera funzione. I suoi parametri e il risultato sono spiegati separatamente dal comando API che richiama.
- FindNamedScript scorre gli indici correnti e restituisce la prima corrispondenza esatta del nome visualizzato o -1. I nomi possono essere ripetuti, gli indici possono spostarsi in seguito.
- Array di int: indici 0..N-1 o un array vuoto. Gli elementi sono numeri, non nomi o voci di testo.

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
        var index = FindNamedScript("Mining");
        if (Truth(index >= 0))
        {
            UO.Print(Convert.ToString(index));
        }
        else
        {
            UO.Print("Name not found");
        }

        return null;
    }

    dynamic FindNamedScript(dynamic wanted)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(UO.GetScriptName(index) == wanted))
            {
                return index;
            }
        }

        return -1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
