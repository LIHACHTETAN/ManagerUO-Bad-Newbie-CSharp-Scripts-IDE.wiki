[Українська](API-UO-CancelGump) · [Русский](RU-API-UO-CancelGump) · [English](EN-API-UO-CancelGump) · [Deutsch](DE-API-UO-CancelGump) · [Français](FR-API-UO-CancelGump) · [Italiano](IT-API-UO-CancelGump) · [Español](ES-API-UO-CancelGump) · [繁體中文](ZH-TW-API-UO-CancelGump) · [日本語](JA-API-UO-CancelGump) · [한국어](KO-API-UO-CancelGump)

# UO.CancelGump

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.CancelGump();
void UO.CancelGump(object? arg0);
```

Chiude il gump del server selezionato tramite un risolutore compatibile CloseSimpleGump.

## Parametri

- `gumpId` - Opzionale int/valore numerico. Il risolutore cerca prima un server/locale serial corrispondente, quindi l'indice Gump del server. Senza argomenti, viene passato -1 e viene selezionato l'ultimo gump.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- Un argomento denominato gumpId non garantisce di cercare solo ID. CloseGumpUnsafe per il server gump invia il pulsante 0, quindi elimina la finestra locale. Se il gump non viene trovato, non viene eseguita alcuna azione. Questo non è CancelMenu, né sta cancellando il WaitGump in sospeso.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiudi l'ultimo gump - script diretto

**Parametri e flusso di esecuzione:**

- Il modulo senza argomento seleziona l'ultimo server gump disponibile.

```csharp
UO.CancelGump();
```

### 2. Chiudi il gump con la nota ID - funzione di script

**Parametri e flusso di esecuzione:**

- Viene utilizzato l'effettivo ID del primo gump; l'elenco potrebbe cambiare tra una chiamata e l'altra.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetGumpID(0);
    if (Truth(id != 0))
    {
        UO.CancelGump(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Ultimo indice esplicito: classe di script

**Parametri e flusso di esecuzione:**

- Il valore -1 seleziona esplicitamente l'ultimo gump nel risolutore.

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
        UO.CancelGump(-1);
        return null;
    }
}
```
