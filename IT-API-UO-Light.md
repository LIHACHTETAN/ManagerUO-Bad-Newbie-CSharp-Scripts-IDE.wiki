[Українська](API-UO-Light) · [Русский](RU-API-UO-Light) · [English](EN-API-UO-Light) · [Deutsch](DE-API-UO-Light) · [Français](FR-API-UO-Light) · [Italiano](IT-API-UO-Light) · [Español](ES-API-UO-Light) · [繁體中文](ZH-TW-API-UO-Light) · [日本語](JA-API-UO-Light) · [한국어](KO-API-UO-Light)

# UO.Light

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Light();
void UO.Light(object? arg0);
```

Imposta localmente l'illuminazione generale del client.

## Parametri

- `value` — Intero opzionale: 0..30, limitato a questo intervallo. La forma senza argomenti utilizza 0; Questa è una scrittura, non una lettura.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias passa Arg(0), dove l'argomento mancante è 0. SetLight assegna a Light.Overall e Light.RealOverall un valore in byte limitato.
- Non modifica l'illuminazione degli altri giocatori e non lo richiede al server. Il seguente pacchetto di server di illuminazione può sostituire il valore.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Imposta localmente l'illuminazione generale del client.

```csharp
UO.Light();
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteLegacyManualAlias passa Arg(0), dove l'argomento mancante è 0. SetLight assegna a Light.Overall e Light.RealOverall un valore in byte limitato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Light(15);
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Non modifica l'illuminazione degli altri giocatori e non lo richiede al server. Il seguente pacchetto di server di illuminazione può sostituire il valore.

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
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```
