[Українська](API-UO-AutoMenu) · [Русский](RU-API-UO-AutoMenu) · [English](EN-API-UO-AutoMenu) · [Deutsch](DE-API-UO-AutoMenu) · [Français](FR-API-UO-AutoMenu) · [Italiano](IT-API-UO-AutoMenu) · [Español](ES-API-UO-AutoMenu) · [繁體中文](ZH-TW-API-UO-AutoMenu) · [日本語](JA-API-UO-AutoMenu) · [한국어](KO-API-UO-AutoMenu)

# UO.AutoMenu

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.AutoMenu(object? arg0, object? arg1);
```

Registra un hook di menu persistente: quando viene visualizzato un menu del server con una didascalia adatta, il client seleziona la voce appropriata. La chiamata non apre il menu e non lo attende in modo sincrono.

## Parametri

- `prompt` — sottostringa del titolo del menu del server.
- `choice` — sottostringa della firma della voce di menu.

## Valore restituito

`void`. La chiamata registra solo un hook e non segnala se il menu è stato trovato o se la voce è stata selezionata con successo.

## Comportamento

- Ogni volta che il client viene aggiornato, l'hook cerca un menu del server che non è stato ancora chiuso e il cui titolo contiene `prompt`. Se viene trovato un elemento la cui firma contiene `choice`, il client lo seleziona. L'hook rimane registrato dopo la selezione, quindi funzionerà sui successivi menu di abbinamento. Puoi rimuovere i ganci usando `UO.CancelMenu()`.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Attendi un menu dal titolo "Scegli materiale" e seleziona la voce con il testo "Rame". - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Attendi un menu dal titolo "Scegli materiale" e seleziona la voce con il testo "Rame".

```csharp
UO.AutoMenu("Choose material", "Copper");
```

### 2. Le sottostringhe vengono confrontate senza distinzione tra maiuscole e minuscole; l'aggancio influisce anche sui successivi menu abbinati. - funzione di script

**Parametri e flusso di esecuzione:**

- Le sottostringhe vengono confrontate senza distinzione tra maiuscole e minuscole; l'aggancio influisce anche sui successivi menu abbinati.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    return null;
}
```

### 3. Registra un hook per la durata di questa attività, quindi elimina tutti gli hook per questo client. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Registra un hook per la durata di questa attività, quindi elimina tutti gli hook per questo client.
- È possibile eseguire altre azioni di script prima che venga visualizzato il menu.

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
        UO.AutoMenu("Choose material", "Iron");
        UO.CancelMenu();
        return null;
    }
}
```
