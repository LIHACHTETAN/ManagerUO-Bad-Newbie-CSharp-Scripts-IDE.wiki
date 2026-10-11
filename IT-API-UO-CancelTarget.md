[Українська](API-UO-CancelTarget) · [Русский](RU-API-UO-CancelTarget) · [English](EN-API-UO-CancelTarget) · [Deutsch](DE-API-UO-CancelTarget) · [Français](FR-API-UO-CancelTarget) · [Italiano](IT-API-UO-CancelTarget) · [Español](ES-API-UO-CancelTarget) · [繁體中文](ZH-TW-API-UO-CancelTarget) · [日本語](JA-API-UO-CancelTarget) · [한국어](KO-API-UO-CancelTarget)

# UO.CancelTarget

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.CancelTarget();
```

Annulla il cursore attivo e cancella le risposte preparate del mirino.

## Parametri

Non ci sono parametri.

## Valore restituito

void - nessun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. Metadati object? per i moduli compatibili non cambia il risultato effettivo void.

## Comportamento

- Le risposte già inviate al server non vengono richiamate.
- La destinazione della richiamata locale viene annullata; Per una destinazione del server attiva, viene inviato un annullamento della destinazione.
- La coda è comune al client: il suo svuotamento vale per le risposte predisposte di tutte le procedure.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Impreparato: script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti.
- La risposta in sospeso a self viene eliminata.

```csharp
UO.WaitTargetSelf();
UO.CancelTarget();
```

### 2. Sostituisci un punto preparato in precedenza - funzione script

**Parametri e flusso di esecuzione:**

- 1445/1690/0 è un esempio di un nuovo punto nel mondo.
- Le vecchie risposte vengono rimosse prima di impostare un nuovo obiettivo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

### 3. Rifiuta dopo il timeout - classe di script

**Parametri e flusso di esecuzione:**

- UO.Wait=1000 ms è una limitazione di questo esempio.
- Viene controllata la coda rimanente, non il successo dell'abilità. Se non è presente il mirino del server, il successivo comando esterno non riceverà la vecchia risposta.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
