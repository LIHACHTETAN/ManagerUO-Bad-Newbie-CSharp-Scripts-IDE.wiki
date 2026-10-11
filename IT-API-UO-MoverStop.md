[Українська](API-UO-MoverStop) · [Русский](RU-API-UO-MoverStop) · [English](EN-API-UO-MoverStop) · [Deutsch](DE-API-UO-MoverStop) · [Français](FR-API-UO-MoverStop) · [Italiano](IT-API-UO-MoverStop) · [Español](ES-API-UO-MoverStop) · [繁體中文](ZH-TW-API-UO-MoverStop) · [日本語](JA-API-UO-MoverStop) · [한국어](KO-API-UO-MoverStop)

# UO.MoverStop

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.MoverStop();
```

Interrompe il percorso automatico di Pathfinder.

## Parametri

Non ci sono parametri.

## Valore restituito

void - nessun valore restituito. Chiama su una linea separata; non è true/false o il numero di passi.

## Comportamento

- Rimuove il movimento automatico locale. I passaggi già inviati e le conferme del server non vengono richiamati.
- Questo non è TerminateAll: l'esecuzione delle restanti righe di script e di altre procedure continua.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Rimuovi percorso - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti.
- Il comando non restituisce un codice di successo.

```csharp
UO.MoverStop();
```

### 2. Fermati solo quando il percorso è attivo - funzione script

**Parametri e flusso di esecuzione:**

- Move() legge il movimento automatico.
- Print — messaggio di script locale; non è una conferma del server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Move()))
    {
        UO.MoverStop();
        UO.Print("Route stopped");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Smetti di muoverti e controlla la posizione - classe di script

**Parametri e flusso di esecuzione:**

- UO.Wait=100 ms consente al client di elaborare gli eventi successivi.
- Dopo l'arresto le coordinate vengono lette separatamente; il ritardo non garantisce la ricezione di tutti i riconoscimenti di rete.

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
        UO.MoverStop();
        await Delay(100);
        UO.Print(Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
