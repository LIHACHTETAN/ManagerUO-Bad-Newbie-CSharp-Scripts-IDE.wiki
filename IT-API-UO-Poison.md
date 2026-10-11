[Українська](API-UO-Poison) · [Русский](RU-API-UO-Poison) · [English](EN-API-UO-Poison) · [Deutsch](DE-API-UO-Poison) · [Français](FR-API-UO-Poison) · [Italiano](IT-API-UO-Poison) · [Español](ES-API-UO-Poison) · [繁體中文](ZH-TW-API-UO-Poison) · [日本語](JA-API-UO-Poison) · [한국어](KO-API-UO-Poison)

# UO.Poison

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Poison();
void UO.Poison(object? arg0);
```

Utilizza l'abilità Avvelenamento, se necessario, su un determinato bersaglio.

## Parametri

- `target` - Opzionale serial/alias target. Nessun argomento - solo UseSkill("Avvelenamento"). Con argomento - UseSkillAtTarget("Avvelenamento", bersaglio).

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Il comando legacy registrato non è un getter per la resistenza all'avvelenamento o lo stato dell'avvelenamento. Il ramo evoca l'abilità e la scarta 1/0.
- In un modulo con un bersaglio, UseSkillAtTarget controlla un serial positivo, prepara il bersaglio prima di richiedere l'abilità; se l'abilità non viene accettata, annulla il bersaglio. L'avvelenamento del bersaglio da parte del server non è garantito.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Utilizza l'abilità Avvelenamento, se necessario, su un determinato bersaglio.

```csharp
UO.Poison();
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Il comando legacy registrato non è un getter per la resistenza all'avvelenamento o lo stato dell'avvelenamento. Il ramo evoca l'abilità e la scarta 1/0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.Poison("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- In un modulo con un bersaglio, UseSkillAtTarget controlla un serial positivo, prepara il bersaglio prima di richiedere l'abilità; se l'abilità non viene accettata, annulla il bersaglio. L'avvelenamento del bersaglio da parte del server non è garantito.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Poison(id);
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
