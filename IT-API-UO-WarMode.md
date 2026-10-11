[Українська](API-UO-WarMode) · [Русский](RU-API-UO-WarMode) · [English](EN-API-UO-WarMode) · [Deutsch](DE-API-UO-WarMode) · [Français](FR-API-UO-WarMode) · [Italiano](IT-API-UO-WarMode) · [Español](ES-API-UO-WarMode) · [繁體中文](ZH-TW-API-UO-WarMode) · [日本語](JA-API-UO-WarMode) · [한국어](KO-API-UO-WarMode)

# UO.WarMode

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.WarMode();
void UO.WarMode(object? arg0);
```

Legge o interroga la modalità di combattimento del personaggio.

## Parametri

- `mode` - Opzionale int: 0 disabilita, qualsiasi valore diverso da zero abilita. Il modulo senza argomenti legge solo.

## Valore restituito

Nessun argomento Flag numerico int: 1 - giocatore attuale in modalità combattimento, 0 - modalità pacifica/nessun giocatore. Con la modalità - null non vi è alcun risultato.

## Comportamento

- WarMode() legge Player.InWarMode localmente. WarMode(mode) richiama GameActions.ToggleWarMode con la modalità selezionata; senza Player la richiesta non viene eseguita.
- Non assegnare il risultato di un modulo con un argomento a una variabile. La rilettura immediata non costituisce una conferma online.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Legge o interroga la modalità di combattimento del personaggio.

```csharp
var active = UO.WarMode();
UO.Print(active);
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- WarMode() legge Player.InWarMode localmente. WarMode(mode) richiama GameActions.ToggleWarMode con la modalità selezionata; senza Player la richiesta non viene eseguita.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WarMode(1);
    UO.Wait(250);
    UO.Print(UO.WarMode());
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Non assegnare il risultato di un modulo con un argomento a una variabile. La rilettura immediata non costituisce una conferma online.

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
        var before = UO.WarMode();
        UO.WarMode(0);
        UO.Print(before);
        return null;
    }
}
```
