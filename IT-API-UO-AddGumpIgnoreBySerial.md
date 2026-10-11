[Українська](API-UO-AddGumpIgnoreBySerial) · [Русский](RU-API-UO-AddGumpIgnoreBySerial) · [English](EN-API-UO-AddGumpIgnoreBySerial) · [Deutsch](DE-API-UO-AddGumpIgnoreBySerial) · [Français](FR-API-UO-AddGumpIgnoreBySerial) · [Italiano](IT-API-UO-AddGumpIgnoreBySerial) · [Español](ES-API-UO-AddGumpIgnoreBySerial) · [繁體中文](ZH-TW-API-UO-AddGumpIgnoreBySerial) · [日本語](JA-API-UO-AddGumpIgnoreBySerial) · [한국어](KO-API-UO-AddGumpIgnoreBySerial)

# UO.AddGumpIgnoreBySerial

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.AddGumpIgnoreBySerial(object? arg0);
```

Aggiunge il serial gump all'elenco delle eccezioni locali utilizzato da `UO.GetGumpInfo`.

## Parametri

- `Serial` è un gump numerico serial che restituisce `UO.GetGumpInfo`.

## Valore restituito

`void`. L'aggiunta di serial non chiude la finestra né conferma che il server l'ha elaborato.

## Comportamento

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Elimina il gump con serial 1073741824 dal risultato UO.GetGumpInfo. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Elimina il gump con serial 1073741824 dal risultato UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreBySerial(1073741824);
```

### 2. Passa serial dalla variabile. - funzione di script

**Parametri e flusso di esecuzione:**

- Passa serial dalla variabile.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ignoredSerial = 1073741824;
    UO.AddGumpIgnoreBySerial(ignoredSerial);
    return null;
}
```

### 3. Elimina due gump serial dall'output di GetGumpInfo. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Elimina due gump serial dall'output di GetGumpInfo.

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
        UO.AddGumpIgnoreBySerial(1073741824);
        UO.AddGumpIgnoreBySerial(1073741825);
        return null;
    }
}
```
