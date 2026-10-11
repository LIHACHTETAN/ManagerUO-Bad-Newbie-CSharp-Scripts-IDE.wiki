[Українська](API-UO-SetContextMenuHook) · [Русский](RU-API-UO-SetContextMenuHook) · [English](EN-API-UO-SetContextMenuHook) · [Deutsch](DE-API-UO-SetContextMenuHook) · [Français](FR-API-UO-SetContextMenuHook) · [Italiano](IT-API-UO-SetContextMenuHook) · [Español](ES-API-UO-SetContextMenuHook) · [繁體中文](ZH-TW-API-UO-SetContextMenuHook) · [日本語](JA-API-UO-SetContextMenuHook) · [한국어](KO-API-UO-SetContextMenuHook)

# UO.SetContextMenuHook

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.SetContextMenuHook(object? arg0, object? arg1);
```

Registra una selezione una tantum di una voce del menu contestuale.

## Parametri

- `MenuID` — Seriale dell'oggetto menu, ridotto a uint; 0 si adatta a qualsiasi serial. Questo non è il server gump ID.
- `EntryNumber` — Indice del punto zero; un valore negativo disabilita l'hook di contesto in sospeso. 0..GetArrayLength(UO.GetContextMenu())-1.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge passa i dati a _manager.SetContextMenuHook, dove è archiviato _contextMenuSerial/_contextMenuEntry. Il gestore ProcessMenuHooks attende un menu contestuale corrispondente esistente.
- Se SelectYokoItem ha esito positivo, i campi vengono cancellati in 0/-1. Il menu non è richiesto da questo setter: utilizzare solo RequestContextMenu. La chiamata in sé non blocca né conferma l'azione del server.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Registra una selezione una tantum di una voce del menu contestuale.

```csharp
UO.SetContextMenuHook(0, 0);
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge passa i dati a _manager.SetContextMenuHook, dove è archiviato _contextMenuSerial/_contextMenuEntry. Il gestore ProcessMenuHooks attende un menu contestuale corrispondente esistente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Se SelectYokoItem ha esito positivo, i campi vengono cancellati in 0/-1. Il menu non è richiesto da questo setter: utilizzare solo RequestContextMenu. La chiamata in sé non blocca né conferma l'azione del server.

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
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```
