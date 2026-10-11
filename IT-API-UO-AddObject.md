[Українська](API-UO-AddObject) · [Русский](RU-API-UO-AddObject) · [English](EN-API-UO-AddObject) · [Deutsch](DE-API-UO-AddObject) · [Français](FR-API-UO-AddObject) · [Italiano](IT-API-UO-AddObject) · [Español](ES-API-UO-AddObject) · [繁體中文](ZH-TW-API-UO-AddObject) · [日本語](JA-API-UO-AddObject) · [한국어](KO-API-UO-AddObject)

# UO.AddObject

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.AddObject(object? arg0);
void UO.AddObject(object? arg0, object? arg1);
```

Memorizza un oggetto denominato serial per un utilizzo successivo da parte degli script. La forma a due argomenti specifica immediatamente l'oggetto; un argomento attiva la selezione di un oggetto tramite il cursore.

## Parametri

- `name` è un nome non vuoto con il quale l'oggetto sarà disponibile in fase di runtime.
- `objectRawId` - serial o un nome di oggetto già salvato. L'overload con un argomento non accetta questo parametro, ma richiede invece la selezione di un oggetto.

## Valore restituito

`void`. Controllare l'associazione salvata leggendo l'oggetto per nome; la chiamata non restituisce serial.

## Comportamento

- Dati due argomenti, il runtime risolve `objectRawId` e memorizza serial sotto `name`. Con un argomento, il client richiede una selezione di oggetto: viene selezionato l'oggetto o mobile, ma non la cella della carta. Prima della selezione viene cancellata la precedente associazione con lo stesso nome; cancellando/perdendo il cursore non lo si ripristina.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Salva serial di un oggetto conosciuto con un nome conveniente. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Salva serial di un oggetto conosciuto con un nome conveniente.

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

### 2. Richiedere la selezione di un elemento oppure mobile con il cursore e denominarlo target. - funzione di script

**Parametri e flusso di esecuzione:**

- Richiedere la selezione di un elemento oppure mobile con il cursore e denominarlo target.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("target");
    return null;
}
```

### 3. Salvando nuovamente il nome si sostituisce l'associazione con un nuovo serial. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Salvando nuovamente il nome si sostituisce l'associazione con un nuovo serial.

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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```
