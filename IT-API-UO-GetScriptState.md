[Українська](API-UO-GetScriptState) · [Русский](RU-API-UO-GetScriptState) · [English](EN-API-UO-GetScriptState) · [Deutsch](DE-API-UO-GetScriptState) · [Français](FR-API-UO-GetScriptState) · [Italiano](IT-API-UO-GetScriptState) · [Español](ES-API-UO-GetScriptState) · [繁體中文](ZH-TW-API-UO-GetScriptState) · [日本語](JA-API-UO-GetScriptState) · [한국어](KO-API-UO-GetScriptState)

# UO.GetScriptState

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.GetScriptState(object? arg0);
```

Legge lo stato di esecuzione per indice.

## Parametri

- `ScriptIndex` - Obbligatorio ScriptIndex - intero, indice da zero a fresco GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

## Valore restituito

int — codice di stato: 0 = no/sconosciuto, 1 = in esecuzione, 2 = pausa. Questo non è un bool: confronta esplicitamente con 1 o 2.

## Comportamento

- Vengono presi in considerazione i lanci in corso e quelli in pausa; sono esclusi quelli completati e che hanno ricevuto richiesta di cancellazione. Uno script in esecuzione solitamente tiene conto di se stesso. Il semplice caricamento della scheda IDE non è considerato un lancio.
- Gli indici sono le posizioni correnti nell'ordine di avvio. L'avvio/l'arresto degli script può spostare le posizioni. Chiamate diverse non formano un'istantanea atomica comune; rileggere l'elenco prima del successivo comando di controllo.
- GetScriptsList fornisce gli indici, GetScriptsCount la quantità, GetScriptState il codice dei tre stati. Non sostituire l'uno con l'altro né trattare qualsiasi risultato diverso da zero come il valore di true.
- Vengono prese in considerazione la pausa manuale/debug e la pausa di spegnimento configurata. Lo stato 1 non garantisce che lo script stia attualmente consumando CPU o ricevendo dati dal server.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Prima chiamata e risultato: script diretto

**Parametri e flusso di esecuzione:**

- Esegui lo script C# fornito. Il numero 0, dove viene passato, denota l'indice; le parentesi vuote non significano argomenti. Il testo Print è solo un messaggio di esempio.
- Vengono prese in considerazione la pausa manuale/debug e la pausa di spegnimento configurata. Lo stato 1 non garantisce che lo script stia attualmente consumando CPU o ricevendo dati dal server.
- int — codice di stato: 0 = no/sconosciuto, 1 = in esecuzione, 2 = pausa. Questo non è un bool: confronta esplicitamente con 1 o 2.
- Obbligatorio ScriptIndex è un numero intero, indice da zero dal nuovo GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

```csharp
int state = UO.GetScriptState(0);
string text = state switch
{
    1 => "running",
    2 => "paused",
    _ => "unknown"
};
UO.Print(text);
```

### 2. Utilizzare in un ciclo o in una condizione: funzione dello script

**Parametri e flusso di esecuzione:**

- This is a specific example of command sharing. Array indexing starts from zero; Please check the length before handling. UO.Wait(250), dove viene utilizzato, attende 250 millisecondi.
- Vengono prese in considerazione la pausa manuale/debug e la pausa di spegnimento configurata. Lo stato 1 non garantisce che lo script stia attualmente consumando CPU o ricevendo dati dal server.
- int — codice di stato: 0 = no/sconosciuto, 1 = in esecuzione, 2 = pausa. Questo non è un bool: confronta esplicitamente con 1 o 2.
- Obbligatorio ScriptIndex è un numero intero, indice da zero dal nuovo GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var paused = 0;
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            paused += 1;
        }
    }

    UO.Print(Convert.ToString(paused));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Sotto Main c'è l'intera funzione. I suoi parametri e il risultato sono spiegati separatamente dal comando API che richiama.
- IsScriptActive converte 1 e 2 in true e 0 in false. GetScriptState stesso restituisce ancora un codice di stato numerico.
- int — codice di stato: 0 = no/sconosciuto, 1 = in esecuzione, 2 = pausa. Questo non è un bool: confronta esplicitamente con 1 o 2.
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
        if (Truth(Truth(IsScriptActive(0)) == true))
        {
            UO.Print("running or paused");
        }
        else
        {
            UO.Print("not active");
        }

        return null;
    }

    dynamic IsScriptActive(dynamic index)
    {
        var state = UO.GetScriptState(index);
        return Truth(state == 1) || Truth(state == 2);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
