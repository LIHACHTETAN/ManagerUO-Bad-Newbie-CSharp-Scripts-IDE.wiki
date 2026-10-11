[Українська](API-UO-ClientMarkChar) · [Русский](RU-API-UO-ClientMarkChar) · [English](EN-API-UO-ClientMarkChar) · [Deutsch](DE-API-UO-ClientMarkChar) · [Français](FR-API-UO-ClientMarkChar) · [Italiano](IT-API-UO-ClientMarkChar) · [Español](ES-API-UO-ClientMarkChar) · [繁體中文](ZH-TW-API-UO-ClientMarkChar) · [日本語](JA-API-UO-ClientMarkChar) · [한국어](KO-API-UO-ClientMarkChar)

# UO.ClientMarkChar

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.ClientMarkChar(object? arg0, object? arg1);
```

Aggiorna le etichette del client LastTarget e/o LastAttack.

## Parametri

- `actionIndex` - int: 1 - LastTarget; 2 - LastAttack; 3 - entrambi. Altri valori stampano un errore.
- `id` — Numero seriale dell'oggetto o nome supportato di self/backpack/lasttarget/oggetto salvato; le stringhe numeriche e le stringhe 0x vengono risolte dal runtime.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- ClientMarkChar modifica gli obiettivi salvati senza inviare un attacco o rispondere al server di destinazione. I comandi successivi possono utilizzare la nuova etichetta.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Aggiornamento LastTarget - script diretto

**Parametri e flusso di esecuzione:**

- Il bersaglio salvato diventa il tuo personaggio.

```csharp
UO.ClientMarkChar(1,"self");
```

### 2. Aggiorna entrambe le etichette: funzione script

**Parametri e flusso di esecuzione:**

- Quest'ultimo target viene utilizzato per entrambi i tag client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClientMarkChar(3, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Azione errata - Classe script

**Parametri e flusso di esecuzione:**

- Zero non fa parte del set di azioni e genera un messaggio di errore.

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
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```
