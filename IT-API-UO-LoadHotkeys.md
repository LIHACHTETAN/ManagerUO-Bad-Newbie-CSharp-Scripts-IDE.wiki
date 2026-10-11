[Українська](API-UO-LoadHotkeys) · [Русский](RU-API-UO-LoadHotkeys) · [English](EN-API-UO-LoadHotkeys) · [Deutsch](DE-API-UO-LoadHotkeys) · [Français](FR-API-UO-LoadHotkeys) · [Italiano](IT-API-UO-LoadHotkeys) · [Español](ES-API-UO-LoadHotkeys) · [繁體中文](ZH-TW-API-UO-LoadHotkeys) · [日本語](JA-API-UO-LoadHotkeys) · [한국어](KO-API-UO-LoadHotkeys)

# UO.LoadHotkeys

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.LoadHotkeys();
```

Carica macro e tasti di scelta rapida salvati.

## Parametri

Non ci sono parametri.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- LoadHotkeys chiama _world.Macros.Load tramite Invoke. La tabella macro corrente viene sostituita con i dati del profilo locale.
- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Carica macro e tasti di scelta rapida salvati.

```csharp
UO.LoadHotkeys();
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- LoadHotkeys chiama _world.Macros.Load tramite Invoke. La tabella macro corrente viene sostituita con i dati del profilo locale.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.LoadHotkeys();
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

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
        UO.LoadHotkeys();
        UO.Print("Macros loaded");
        return null;
    }
}
```
