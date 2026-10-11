[Українська](API-UO-AddGumpIgnoreByID) · [Русский](RU-API-UO-AddGumpIgnoreByID) · [English](EN-API-UO-AddGumpIgnoreByID) · [Deutsch](DE-API-UO-AddGumpIgnoreByID) · [Français](FR-API-UO-AddGumpIgnoreByID) · [Italiano](IT-API-UO-AddGumpIgnoreByID) · [Español](ES-API-UO-AddGumpIgnoreByID) · [繁體中文](ZH-TW-API-UO-AddGumpIgnoreByID) · [日本語](JA-API-UO-AddGumpIgnoreByID) · [한국어](KO-API-UO-AddGumpIgnoreByID)

# UO.AddGumpIgnoreByID

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.AddGumpIgnoreByID(object? arg0);
```

Aggiunge il gump numerico ID all'elenco delle eccezioni locali utilizzato da `UO.GetGumpInfo`.

## Parametri

- `ID` è un gump numerico ID che restituisce `UO.GetGumpInfo`.

## Valore restituito

`void`. L'aggiunta di ID non chiude la finestra né conferma che il server l'ha elaborato.

## Comportamento

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Elimina il gump con ID 123 dal risultato di UO.GetGumpInfo. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Elimina il gump con ID 123 dal risultato di UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreByID(123);
```

### 2. Memorizza ID in una variabile prima di lanciare l'eccezione. - funzione di script

**Parametri e flusso di esecuzione:**

- Memorizza ID in una variabile prima di lanciare l'eccezione.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ignoredId = 123;
    UO.AddGumpIgnoreByID(ignoredId);
    return null;
}
```

### 3. Aggiungi un po' di ID; ogni eccezione influisce su GetGumpInfo. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Aggiungi un po' di ID; ogni eccezione influisce su GetGumpInfo.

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
        UO.AddGumpIgnoreByID(123);
        UO.AddGumpIgnoreByID(456);
        return null;
    }
}
```
