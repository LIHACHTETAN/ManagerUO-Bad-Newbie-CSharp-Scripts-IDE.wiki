[Українська](API-UO-SetSeason) · [Русский](RU-API-UO-SetSeason) · [English](EN-API-UO-SetSeason) · [Deutsch](DE-API-UO-SetSeason) · [Français](FR-API-UO-SetSeason) · [Italiano](IT-API-UO-SetSeason) · [Español](ES-API-UO-SetSeason) · [繁體中文](ZH-TW-API-UO-SetSeason) · [日本語](JA-API-UO-SetSeason) · [한국어](KO-API-UO-SetSeason)

# UO.SetSeason

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.SetSeason(object? arg0);
```

Cambia localmente la stagione visualizzata.

## Parametri

- `season` — int: 0..4; i valori inferiori a 0/sopra 4 sono limitati al confine più vicino. Il numero corrisponde all'enumerazione Season del cliente.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge.SetSeason chiama _world.ChangeSeason((Season)clamp(season,0,4), -1). Questa è una visualizzazione del mondo del cliente e non una richiesta di cambiare la stagione del server.
- I dati del server potrebbero successivamente cambiare nuovamente la stagione. Il comando non modifica la mappa, il meteo del server o la data del calendario.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Cambia localmente la stagione visualizzata.

```csharp
UO.SetSeason(0);
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge.SetSeason chiama _world.ChangeSeason((Season)clamp(season,0,4), -1). Questa è una visualizzazione del mondo del cliente e non una richiesta di cambiare la stagione del server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSeason(4);
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- I dati del server potrebbero successivamente cambiare nuovamente la stagione. Il comando non modifica la mappa, il meteo del server o la data del calendario.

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
        UO.SetSeason(99);
        UO.Print("Season clamped to 4");
        return null;
    }
}
```
