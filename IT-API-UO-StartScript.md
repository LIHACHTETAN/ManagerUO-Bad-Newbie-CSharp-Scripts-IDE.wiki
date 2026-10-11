[Українська](API-UO-StartScript) · [Русский](RU-API-UO-StartScript) · [English](EN-API-UO-StartScript) · [Deutsch](DE-API-UO-StartScript) · [Français](FR-API-UO-StartScript) · [Italiano](IT-API-UO-StartScript) · [Español](ES-API-UO-StartScript) · [繁體中文](ZH-TW-API-UO-StartScript) · [日本語](JA-API-UO-StartScript) · [한국어](KO-API-UO-StartScript)

# UO.StartScript

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.StartScript(object? arg0);
```

## Parametri

## Valore restituito

int: numero di esecuzioni attive dall'esecuzione accettata; 65535 (0xFFFF) = errore di avvio. Questo non è l'indice del nuovo script, né è un bool, né il risultato del completamento.

## Comportamento

- Vengono presi in considerazione i lanci in corso e quelli in pausa; sono esclusi quelli completati e che hanno ricevuto richiesta di cancellazione. Uno script in esecuzione solitamente tiene conto di se stesso. Il semplice caricamento della scheda IDE non è considerato un lancio.
- Gli indici sono le posizioni correnti nell'ordine di avvio. L'avvio/l'arresto degli script può spostare le posizioni. Chiamate diverse non formano un'istantanea atomica comune; rileggere l'elenco prima del successivo comando di controllo.
- GetScriptsList fornisce gli indici, GetScriptsCount la quantità, GetScriptState il codice dei tre stati. Non sostituire l'uno con l'altro né trattare qualsiasi risultato diverso da zero come il valore di true.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Prima chiamata e risultato: script diretto

**Parametri e flusso di esecuzione:**

- Esegui lo script C# fornito. Il numero 0, dove viene passato, denota l'indice; le parentesi vuote non significano argomenti. Il testo Print è solo un messaggio di esempio.
- Prima degli esempi, creare separatamente i file Worker.csx specificati. Un percorso non valido/inaccessibile, un Main inappropriato, un C# disabilitato o una corsa parallela disabilitata comporteranno un errore. Se la corsa precedente è ancora interrotta, è possibile un nuovo tentativo ritardato; accettare l'inizio non significa completamento. Un breve script potrebbe terminare prima di leggere la quantità restituita.
- int: numero di esecuzioni attive dall'esecuzione accettata; 65535 (0xFFFF) = errore di avvio. Questo non è l'indice del nuovo script, né è un bool, né il risultato del completamento.
- Obbligatorio ScriptPath è una stringa. Il percorso relativo inizia nella cartella AutoLoad di questo client; il percorso assoluto è accettabile. Racchiudere i percorsi con spazi tra virgolette. Hai bisogno di .csx con un codice di livello superiore o di un normale .cs/.csproj con un punto di ingresso supportato C#.

```csharp
var count = UO.StartScript("Scripts/Worker.csx");
if (Truth(count==65535))
{
    UO.Print("launch failed");
}
else
{
    UO.Print("Active executions: " + Convert.ToString(count));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Utilizzare in un ciclo o in una condizione: funzione dello script

**Parametri e flusso di esecuzione:**

- This is a specific example of command sharing. Array indexing starts from zero; Please check the length before handling. UO.Wait(250), dove viene utilizzato, attende 250 millisecondi.
- Prima degli esempi, creare separatamente i file Worker.csx specificati. Un percorso non valido/inaccessibile, un Main inappropriato, un C# disabilitato o una corsa parallela disabilitata comporteranno un errore. Se la corsa precedente è ancora interrotta, è possibile un nuovo tentativo ritardato; accettare l'inizio non significa completamento. Un breve script potrebbe terminare prima di leggere la quantità restituita.
- int: numero di esecuzioni attive dall'esecuzione accettata; 65535 (0xFFFF) = errore di avvio. Questo non è l'indice del nuovo script, né è un bool, né il risultato del completamento.
- Obbligatorio ScriptPath è una stringa. Il percorso relativo inizia nella cartella AutoLoad di questo client; il percorso assoluto è accettabile. Racchiudere i percorsi con spazi tra virgolette. Hai bisogno di .csx con un codice di livello superiore o di un normale .cs/.csproj con un punto di ingresso supportato C#.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.StartScript("Scripts/My Worker.csx");
    if (Truth(count != 65535))
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            UO.Print(Convert.ToString(index) + ": " + UO.GetScriptPath(index));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Sotto Main c'è l'intera funzione. I suoi parametri e il risultato sono spiegati separatamente dal comando API che richiama.
- TryStartCSharp confronta il risultato con 65535 e restituisce true/false. Non attende il completamento e non trasforma la quantità in un indice.
- int: numero di esecuzioni attive dall'esecuzione accettata; 65535 (0xFFFF) = errore di avvio. Questo non è l'indice del nuovo script, né è un bool, né il risultato del completamento.
- Obbligatorio ScriptPath è una stringa. Il percorso relativo inizia nella cartella AutoLoad di questo client; il percorso assoluto è accettabile. Racchiudere i percorsi con spazi tra virgolette. Hai bisogno di .csx con un codice di livello superiore o di un normale .cs/.csproj con un punto di ingresso supportato C#.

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
        if (Truth(TryStartCSharp("Scripts/Worker.csx")))
        {
            UO.Print("launch accepted");
        }
        else
        {
            UO.Print("check file, Main and execution settings");
        }

        return null;
    }

    dynamic TryStartCSharp(dynamic fileName)
    {
        var count = UO.StartScript(fileName);
        return Truth(count != 65535);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
