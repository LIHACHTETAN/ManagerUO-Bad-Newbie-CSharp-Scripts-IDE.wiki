[Українська](API-UO-Picking) · [Русский](RU-API-UO-Picking) · [English](EN-API-UO-Picking) · [Deutsch](DE-API-UO-Picking) · [Français](FR-API-UO-Picking) · [Italiano](IT-API-UO-Picking) · [Español](ES-API-UO-Picking) · [繁體中文](ZH-TW-API-UO-Picking) · [日本語](JA-API-UO-Picking) · [한국어](KO-API-UO-Picking)

# UO.Picking

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.Picking();
```

Controlla se il cursore del client è occupato da un oggetto prelevato.

## Parametri

Non ci sono parametri.

## Valore restituito

int 1 - ItemHold.Set abilitato; 0 - non installato. Questo è uno stato del client, non ID o una conferma di consegna del server. Viene preso in considerazione un oggetto raccolto con il mouse o con un altro script.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

## Comportamento

- La lettura non solleva né lascia cadere un oggetto.
- Per il tuo trasferimento, controlla anche il risultato di Drag/DragItem; il cursore occupato di qualcun altro non significa che l'oggetto desiderato è stato preso con successo.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Mostra stato - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti.
- Viene visualizzato 1 o 0.

```csharp
UO.Print(Convert.ToString(UO.Picking()));
```

### 2. Controllare le mani occupate prima della presa - funzione script

**Parametri e flusso di esecuzione:**

- Un argomento Drag indica l'intero stack e timeout=0.
- Picking controlla il cursore condiviso del client. Non eseguire due migrazioni indipendenti contemporaneamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Picking() == 0))
    {
        if (Truth(UO.Drag("loot")))
        {
            var dropped = UO.DropItem("backpack", -1, -1, 0);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Attendi il cursore libero con limite - classe script

**Parametri e flusso di esecuzione:**

- Il controllo viene ripetuto fino a venti volte con pause di 50 ms.
- Il comando non rilascia il cursore né annulla la mossa di qualcun altro.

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
        var tries = 0;
        while (Truth(UO.Picking()) && Truth(tries < 20))
        {
            await Delay(50);
            tries = tries + 1;
        }

        if (Truth(UO.Picking()))
        {
            UO.Print("Cursor is still occupied");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
