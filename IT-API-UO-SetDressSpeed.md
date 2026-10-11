[Українська](API-UO-SetDressSpeed) · [Русский](RU-API-UO-SetDressSpeed) · [English](EN-API-UO-SetDressSpeed) · [Deutsch](DE-API-UO-SetDressSpeed) · [Français](FR-API-UO-SetDressSpeed) · [Italiano](IT-API-UO-SetDressSpeed) · [Español](ES-API-UO-SetDressSpeed) · [繁體中文](ZH-TW-API-UO-SetDressSpeed) · [日本語](JA-API-UO-SetDressSpeed) · [한국어](KO-API-UO-SetDressSpeed)

# UO.SetDressSpeed

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.SetDressSpeed(object? arg0);
```

Imposta una pausa tra le richieste di cambio d'abito.

## Parametri

- `delayms` — int, millisecondi. Il valore è limitato a 10..10000 compreso.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- SetDressSpeed salva lo stato. DressSpeed = max(10, min(10000, ritardi)). Le operazioni sui set salvati ne traggono vantaggio; la velocità delle azioni consentite dal server non cambia.
- Un valore inferiore a 10 diventa 10, un valore maggiore di 10000 diventa 10000. La squadra non indossa né toglie oggetti.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Imposta una pausa tra le richieste di cambio d'abito.

```csharp
UO.SetDressSpeed(250);
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- SetDressSpeed salva lo stato. DressSpeed = max(10, min(10000, ritardi)). Le operazioni sui set salvati ne traggono vantaggio; la velocità delle azioni consentite dal server non cambia.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetDressSpeed(0);
    UO.Print(UO.DressSpeed());
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Un valore inferiore a 10 diventa 10, un valore maggiore di 10000 diventa 10000. La squadra non indossa né toglie oggetti.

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
        UO.SetDressSpeed(20000);
        UO.Print(UO.DressSpeed());
        return null;
    }
}
```
