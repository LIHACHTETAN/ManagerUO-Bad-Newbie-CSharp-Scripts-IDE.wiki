[Українська](API-UO-CancelMove) · [Русский](RU-API-UO-CancelMove) · [English](EN-API-UO-CancelMove) · [Deutsch](DE-API-UO-CancelMove) · [Français](FR-API-UO-CancelMove) · [Italiano](IT-API-UO-CancelMove) · [Español](ES-API-UO-CancelMove) · [繁體中文](ZH-TW-API-UO-CancelMove) · [日本語](JA-API-UO-CancelMove) · [한국어](KO-API-UO-CancelMove)

# UO.CancelMove

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.CancelMove();
```

Disabilita consentendo ulteriori movimenti da parte dello script tramite MoveOff.

## Parametri

Non ci sono parametri.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- Chiama MoveOff, che mette il runtime/manager nello stato MoveEnabled=false. Per abilitare nuovamente il movimento, è necessario MoveOn. Il comando non esegue il rollback dei passaggi già inviati.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Negare il movimento: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- I seguenti comandi di movimento rispettano la risoluzione disattivata.

```csharp
UO.CancelMove();
```

### 2. Consenti nuovamente il movimento - funzione script

**Parametri e flusso di esecuzione:**

- MoveOn ripristina esplicitamente la risoluzione.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelMove();
    UO.MoveOn();
    return null;
}
```

### 3. Arresto protettivo in caso di assenza di connessione - Classe script

**Parametri e flusso di esecuzione:**

- Una connessione disconnessa viene utilizzata come condizione per impedire i passaggi successivi.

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
        if (!(Truth(UO.Connected())))
        {
            UO.CancelMove();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
