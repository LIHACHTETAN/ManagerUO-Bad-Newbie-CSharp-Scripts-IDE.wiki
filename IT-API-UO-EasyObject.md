[Українська](API-UO-EasyObject) · [Русский](RU-API-UO-EasyObject) · [English](EN-API-UO-EasyObject) · [Deutsch](DE-API-UO-EasyObject) · [Français](FR-API-UO-EasyObject) · [Italiano](IT-API-UO-EasyObject) · [Español](ES-API-UO-EasyObject) · [繁體中文](ZH-TW-API-UO-EasyObject) · [日本語](JA-API-UO-EasyObject) · [한국어](KO-API-UO-EasyObject)

# UO.EasyObject

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.EasyObject(object? arg0);
void UO.EasyObject(object? arg0, object? arg1);
```

Memorizza il nome dell'oggetto senza una query di destinazione interattiva.

## Parametri

- `name` — Il nome della voce Oggetti runtime, che si risolve in string.
- `object` - Opzionale serial/link. Senza di esso, GetLastObject viene preservato.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- State.Objects.Set sostituisce la voce del nome. La forma con un argomento utilizza l'ultimo oggetto utilizzato anziché LastTarget. La presenza di un oggetto nel mondo non viene verificata separatamente da questo ramo.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Salva l'ultimo oggetto - script diretto

**Parametri e flusso di esecuzione:**

- Il nome è dato all'attuale LastObject.

```csharp
UO.EasyObject("last-used");
```

### 2. Salva te stesso - funzione script

**Parametri e flusso di esecuzione:**

- La forma a due argomenti preserva il serial passato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EasyObject("me", UO.Self());
    return null;
}
```

### 3. Elimina voce temporanea - Classe script

**Parametri e flusso di esecuzione:**

- Forget cancella solo l'associazione del nome salvata.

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
        UO.EasyObject("temporary", UO.Self());
        UO.Forget("temporary");
        return null;
    }
}
```
