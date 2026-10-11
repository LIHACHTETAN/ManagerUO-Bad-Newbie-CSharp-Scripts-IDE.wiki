[Українська](API-UO-GetContextMenu) · [Русский](RU-API-UO-GetContextMenu) · [English](EN-API-UO-GetContextMenu) · [Deutsch](DE-API-UO-GetContextMenu) · [Français](FR-API-UO-GetContextMenu) · [Italiano](IT-API-UO-GetContextMenu) · [Español](ES-API-UO-GetContextMenu) · [繁體中文](ZH-TW-API-UO-GetContextMenu) · [日本語](JA-API-UO-GetContextMenu) · [한국어](KO-API-UO-GetContextMenu)

# UO.GetContextMenu

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetContextMenu();
```

Legge le stringhe di elementi del modello di menu contestuale corrente.

## Parametri

Non ci sono parametri.

## Valore restituito

Array di stringhe da ServerMenus.Context.GetYokoItems(); se non è presente alcun modello, un array vuoto.

## Comportamento

- Non invia RequestContextMenu e non attende una risposta dal server. Per ottenere un nuovo menu, richiederlo prima separatamente e attendere la visualizzazione del modello. ClearContextMenu cancella il modello dopo la lettura.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Leggi il menu corrente - script diretto

**Parametri e flusso di esecuzione:**

- Viene letto il modello esistente.

```csharp
var entries = UO.GetContextMenu();
for (int i = (int)(0); i <= ArrayLength(entries)-1; i += (int)(1))
{
    UO.Print(entries[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Richiedi e leggi più tardi - Funzione script

**Parametri e flusso di esecuzione:**

- 500 ms - esempio di pausa, non garanzia di risposta del server; un array vuoto è accettabile.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.RequestContextMenu(UO.Self());
    await Delay(500);
    var entries = UO.GetContextMenu();
    UO.Print(Convert.ToString(ArrayLength(entries)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Istantanea prima della pulizia: classe di script

**Parametri e flusso di esecuzione:**

- L'array salvato non scompare dopo aver cancellato il modello di menu.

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
        var entries = UO.GetContextMenu();
        UO.ClearContextMenu();
        UO.Print(Convert.ToString(ArrayLength(entries)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
