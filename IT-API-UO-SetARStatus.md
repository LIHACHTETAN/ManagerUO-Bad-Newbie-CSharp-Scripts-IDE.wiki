[Українська](API-UO-SetARStatus) · [Русский](RU-API-UO-SetARStatus) · [English](EN-API-UO-SetARStatus) · [Deutsch](DE-API-UO-SetARStatus) · [Français](FR-API-UO-SetARStatus) · [Italiano](IT-API-UO-SetARStatus) · [Español](ES-API-UO-SetARStatus) · [繁體中文](ZH-TW-API-UO-SetARStatus) · [日本語](JA-API-UO-SetARStatus) · [한국어](KO-API-UO-SetARStatus)

# UO.SetARStatus

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.SetARStatus(object? arg0);
```

Abilita o disabilita la riconnessione automatica.

## Parametri

- `Value` - 0 si spegne; qualsiasi numero intero diverso da zero include.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge.SetAutoReconnect modifica l'impostazione della riconnessione automatica. Il valore viene interpretato come abilitato != 0; Non è previsto il login/logout immediato al server.
- Modifica l'impostazione del client. Il valore non è il risultato di un test di connessione e non conferma l'elaborazione da parte del server.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Abilita o disabilita la riconnessione automatica.

```csharp
UO.SetARStatus(1);
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge.SetAutoReconnect modifica l'impostazione della riconnessione automatica. Il valore viene interpretato come abilitato != 0; Non è previsto il login/logout immediato al server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetARStatus(0);
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Modifica l'impostazione del client. Il valore non è il risultato di un test di connessione e non conferma l'elaborazione da parte del server.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetARStatus(mode);
    }
}
```
