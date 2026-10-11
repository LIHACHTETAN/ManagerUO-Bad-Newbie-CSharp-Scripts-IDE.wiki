[Українська](API-UO-ConsoleEntryUnicodeReply) · [Русский](RU-API-UO-ConsoleEntryUnicodeReply) · [English](EN-API-UO-ConsoleEntryUnicodeReply) · [Deutsch](DE-API-UO-ConsoleEntryUnicodeReply) · [Français](FR-API-UO-ConsoleEntryUnicodeReply) · [Italiano](IT-API-UO-ConsoleEntryUnicodeReply) · [Español](ES-API-UO-ConsoleEntryUnicodeReply) · [繁體中文](ZH-TW-API-UO-ConsoleEntryUnicodeReply) · [日本語](JA-API-UO-ConsoleEntryUnicodeReply) · [한국어](KO-API-UO-ConsoleEntryUnicodeReply)

# UO.ConsoleEntryUnicodeReply

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.ConsoleEntryUnicodeReply(object? arg0);
```

Risponde con testo al prompt del server attivo tramite MessageManager.SendServerPromptResponse.

## Parametri

- `Text` — Il valore da convertire in una stringa. Una stringa vuota viene inviata come risposta vuota.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- Entrambe le squadre si dirigono a ReplyServerPrompt. Il tipo di pacchetto ASCII/Unicode viene selezionato in base allo stato del prompt del server salvato; Il nome del comando non impone una codifica separata. Se non è presente alcuna richiesta attiva, il manager non invia una risposta.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Risposta al prompt: script diretto

**Parametri e flusso di esecuzione:**

- L'invio si riferisce alla richiesta di input del server corrente.

```csharp
UO.ConsoleEntryUnicodeReply("reply");
```

### 2. Risposta vuota: funzione dello script

**Parametri e flusso di esecuzione:**

- Il testo vuoto viene inviato al manager come risposta vuota.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConsoleEntryUnicodeReply("");
    return null;
}
```

### 3. Risposta dalla variabile - classe script

**Parametri e flusso di esecuzione:**

- Il nome della variabile non influisce sul formato del prompt del server selezionato.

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
        var reply = "New item name";
        UO.ConsoleEntryUnicodeReply(reply);
        return null;
    }
}
```
