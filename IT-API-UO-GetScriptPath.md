[Українська](API-UO-GetScriptPath) · [Русский](RU-API-UO-GetScriptPath) · [English](EN-API-UO-GetScriptPath) · [Deutsch](DE-API-UO-GetScriptPath) · [Français](FR-API-UO-GetScriptPath) · [Italiano](IT-API-UO-GetScriptPath) · [Español](ES-API-UO-GetScriptPath) · [繁體中文](ZH-TW-API-UO-GetScriptPath) · [日本語](JA-API-UO-GetScriptPath) · [한국어](KO-API-UO-GetScriptPath)

# UO.GetScriptPath

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.GetScriptPath(object? arg0);
```

Legge il percorso del file di origine di avvio attivo.

## Parametri

- `ScriptIndex` - Obbligatorio ScriptIndex - intero, indice da zero a fresco GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

## Valore restituito

string: percorso salvato del file sorgente o "" se non è presente alcun indice. Quando si esegue il file, solitamente si tratta del percorso completo; Il comando o l'origine potrebbero non avere un file normale in memoria.

## Comportamento

- Vengono presi in considerazione i lanci in corso e quelli in pausa; sono esclusi quelli completati e che hanno ricevuto richiesta di cancellazione. Uno script in esecuzione solitamente tiene conto di se stesso. Il semplice caricamento della scheda IDE non è considerato un lancio.
- Gli indici sono le posizioni correnti nell'ordine di avvio. L'avvio/l'arresto degli script può spostare le posizioni. Chiamate diverse non formano un'istantanea atomica comune; rileggere l'elenco prima del successivo comando di controllo.
- GetScriptsList fornisce gli indici, GetScriptsCount la quantità, GetScriptState il codice dei tre stati. Non sostituire l'uno con l'altro né trattare qualsiasi risultato diverso da zero come il valore di true.
- ScriptIndex=0 seleziona la prima corsa corrente. Il risultato ne indica la fonte; il comando non apre, salva o esegue questo file.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Prima chiamata e risultato: script diretto

**Parametri e flusso di esecuzione:**

- Esegui lo script C# fornito. Il numero 0, dove viene passato, denota l'indice; le parentesi vuote non significano argomenti. Il testo Print è solo un messaggio di esempio.
- ScriptIndex=0 seleziona la prima corsa corrente. Il risultato ne indica la fonte; il comando non apre, salva o esegue questo file.
- string: percorso salvato del file sorgente o "" se non è presente alcun indice. Quando si esegue il file, solitamente si tratta del percorso completo; Il comando o l'origine potrebbero non avere un file normale in memoria.
- Obbligatorio ScriptIndex è un numero intero, indice da zero dal nuovo GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

```csharp
var index = 0;
var path = UO.GetScriptPath(index);
if (Truth(path!=""))
{
    UO.Print(path);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Utilizzare in un ciclo o in una condizione: funzione dello script

**Parametri e flusso di esecuzione:**

- This is a specific example of command sharing. Array indexing starts from zero; Please check the length before handling. UO.Wait(250), dove viene utilizzato, attende 250 millisecondi.
- ScriptIndex=0 seleziona la prima corsa corrente. Il risultato ne indica la fonte; il comando non apre, salva o esegue questo file.
- string: percorso salvato del file sorgente o "" se non è presente alcun indice. Quando si esegue il file, solitamente si tratta del percorso completo; Il comando o l'origine potrebbero non avere un file normale in memoria.
- Obbligatorio ScriptIndex è un numero intero, indice da zero dal nuovo GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        UO.Print(UO.GetScriptName(index) + " -> " + UO.GetScriptPath(index));
    }

    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Sotto Main c'è l'intera funzione. I suoi parametri e il risultato sono spiegati separatamente dal comando API che richiama.
- ReadScriptPath sostituisce il parametro fallback solo se il percorso è vuoto. Questa è una funzione separata e non un nuovo sovraccarico GetScriptPath.
- string: percorso salvato del file sorgente o "" se non è presente alcun indice. Quando si esegue il file, solitamente si tratta del percorso completo; Il comando o l'origine potrebbero non avere un file normale in memoria.
- Obbligatorio ScriptIndex è un numero intero, indice da zero dal nuovo GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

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
        UO.Print(ReadScriptPath(0, "path unavailable"));
        return null;
    }

    dynamic ReadScriptPath(dynamic index, dynamic fallback)
    {
        var path = UO.GetScriptPath(index);
        if (Truth(path == ""))
        {
            return fallback;
        }

        return path;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
