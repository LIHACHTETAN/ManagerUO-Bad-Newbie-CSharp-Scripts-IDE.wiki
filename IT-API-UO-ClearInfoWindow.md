[Українська](API-UO-ClearInfoWindow) · [Русский](RU-API-UO-ClearInfoWindow) · [English](EN-API-UO-ClearInfoWindow) · [Deutsch](DE-API-UO-ClearInfoWindow) · [Français](FR-API-UO-ClearInfoWindow) · [Italiano](IT-API-UO-ClearInfoWindow) · [Español](ES-API-UO-ClearInfoWindow) · [繁體中文](ZH-TW-API-UO-ClearInfoWindow) · [日本語](JA-API-UO-ClearInfoWindow) · [한국어](KO-API-UO-ClearInfoWindow)

# UO.ClearInfoWindow

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.ClearInfoWindow();
```

Cancella le righe della finestra di testo del client.

## Parametri

Non ci sono parametri.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- TextClear cancella il buffer; se la finestra era aperta, la aggiorna con contenuto vuoto. La finestra non si chiude necessariamente.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Stato chiaro: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Cancella le righe della finestra di testo del client.

```csharp
UO.ClearInfoWindow();
```

### 2. Cancella dopo l'installazione - funzione script

**Parametri e flusso di esecuzione:**

- Cancella una riga della finestra di testo aggiunta in precedenza.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FillInfoWindow("status");
    UO.ClearInfoWindow();
    return null;
}
```

### 3. Rieliminazione: classe di script

**Parametri e flusso di esecuzione:**

- La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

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
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```
