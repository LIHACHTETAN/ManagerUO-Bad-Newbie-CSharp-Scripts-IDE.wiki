[Українська](API-UO-AddChatUserIgnore) · [Русский](RU-API-UO-AddChatUserIgnore) · [English](EN-API-UO-AddChatUserIgnore) · [Deutsch](DE-API-UO-AddChatUserIgnore) · [Français](FR-API-UO-AddChatUserIgnore) · [Italiano](IT-API-UO-AddChatUserIgnore) · [Español](ES-API-UO-AddChatUserIgnore) · [繁體中文](ZH-TW-API-UO-AddChatUserIgnore) · [日本語](JA-API-UO-AddChatUserIgnore) · [한국어](KO-API-UO-AddChatUserIgnore)

# UO.AddChatUserIgnore

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.AddChatUserIgnore(object? arg0);
```

Aggiunge il nome del mittente all'elenco di filtraggio dei messaggi di registro locale. Il filtro opera su questo client e non invia una richiesta al server.

## Parametri

- `UserName` è il nome del mittente del registro. Un valore vuoto o contenente spazi viene ignorato; gli spazi sul bordo vengono rimossi.

## Valore restituito

`void`. Il comando non restituisce un'aggiunta riuscita.

## Comportamento

- Il confronto dei nomi del mittente non fa distinzione tra maiuscole e minuscole. I messaggi provenienti da un nome corrispondente vengono nascosti da un filtro di registro locale; Questo non blocca un giocatore sul server. `UO.ClearChatUserIgnore()` cancella l'intero elenco locale dei nomi. La cancellazione del filtro non ripristina i record che sono già stati esclusi dalla visualizzazione.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Nascondi le nuove voci di registro con questo nome nel tenant corrente. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Nascondi le nuove voci di registro sotto questo nome nel tenant corrente.

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

### 2. Passa il nome tramite una variabile stringa. - funzione di script

**Parametri e flusso di esecuzione:**

- Passa il nome tramite una variabile stringa.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sender = "ExampleVendor";
    UO.AddChatUserIgnore(sender);
    return null;
}
```

### 3. Aggiungi due nomi al filtro locale; la chiamata non li blocca sul server. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Aggiungi due nomi al filtro locale; la chiamata non li blocca sul server.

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
        UO.AddChatUserIgnore("ExampleVendor");
        UO.AddChatUserIgnore("ExamplePlayer");
        return null;
    }
}
```
