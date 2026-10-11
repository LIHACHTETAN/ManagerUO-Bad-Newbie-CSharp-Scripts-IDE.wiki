[Українська](API-UO-RemoveUserStatic) · [Русский](RU-API-UO-RemoveUserStatic) · [English](EN-API-UO-RemoveUserStatic) · [Deutsch](DE-API-UO-RemoveUserStatic) · [Français](FR-API-UO-RemoveUserStatic) · [Italiano](IT-API-UO-RemoveUserStatic) · [Español](ES-API-UO-RemoveUserStatic) · [繁體中文](ZH-TW-API-UO-RemoveUserStatic) · [日本語](JA-API-UO-RemoveUserStatic) · [한국어](KO-API-UO-RemoveUserStatic)

# UO.RemoveUserStatic

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.RemoveUserStatic(object? arg0);
```

Elimina il record statico dell'utente su ID.

## Parametri

- `ID` - int ID, restituito AddUserStatic; non graphic/type.

## Valore restituito

Flag numerico int: 1 - il record è stato cancellato, 0 - ID mancante.

## Comportamento

- Primo stato.UserStatics.Rimuovi; solo se la cancellazione ha esito positivo, viene chiamato bridge.RemoveUserStatic(id). La cancellazione non si applica ai file di mappa statici standard.
- La geometria personalizzata locale viene rimossa dallo stato corrente. Gli elementi del server e gli altri elementi ID non cambiano.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Elimina il record statico dell'utente su ID.

```csharp
UO.Print(UO.RemoveUserStatic(1));
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Primo stato.UserStatics.Rimuovi; solo se la cancellazione ha esito positivo, viene chiamato bridge.RemoveUserStatic(id). La cancellazione non si applica ai file di mappa statici standard.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.RemoveUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- La geometria personalizzata locale viene rimossa dallo stato corrente. Gli elementi del server e gli altri elementi ID non cambiano.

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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            var id = records[0][0];
            UO.Print(UO.RemoveUserStatic(id));
            UO.Print(UO.UserStaticExists(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
