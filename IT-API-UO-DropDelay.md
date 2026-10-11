[Українська](API-UO-DropDelay) · [Русский](RU-API-UO-DropDelay) · [English](EN-API-UO-DropDelay) · [Deutsch](DE-API-UO-DropDelay) · [Français](FR-API-UO-DropDelay) · [Italiano](IT-API-UO-DropDelay) · [Español](ES-API-UO-DropDelay) · [繁體中文](ZH-TW-API-UO-DropDelay) · [日本語](JA-API-UO-DropDelay) · [한국어](KO-API-UO-DropDelay)

# UO.DropDelay

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? arg0);
```

Legge o modifica il ritardo di runtime GrabDelay utilizzato dai trasferimenti di articoli.

## Parametri

- `value` - Ritardo opzionale in millisecondi; limiti del ponte a 50..10000.

## Valore restituito

Senza argomento int con l'attuale GrabDelay. Il modulo di immissione restituisce null anche se i metadati di entrambi i moduli contengono object?.

## Comportamento

- SetDropDelay e GetDropDelay usano lo Stato. GrabDelay. L'impostazione specifica il ritardo dei trasferimenti da parte del client, anziché la conferma del loro completamento da parte del server.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Ritardo di lettura: script diretto

**Parametri e flusso di esecuzione:**

- La lettura restituisce millisecondi.

```csharp
var ms = UO.DropDelay();
UO.Print(Convert.ToString(ms));
```

### 2. Imposta ritardo - Funzione script

**Parametri e flusso di esecuzione:**

- La voce imposta 250 ms.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DropDelay(250);
    return null;
}
```

### 3. Bordo inferiore: classe di script

**Parametri e flusso di esecuzione:**

- Lo zero è limitato a 50 ms, dopodiché viene ripristinato al valore precedente.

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
        var previous = UO.DropDelay();
        UO.DropDelay(0);
        UO.Print(Convert.ToString(UO.DropDelay()));
        UO.DropDelay(previous);
        return null;
    }
}
```
