[Українська](API-UO-TextPrint) · [Русский](RU-API-UO-TextPrint) · [English](EN-API-UO-TextPrint) · [Deutsch](DE-API-UO-TextPrint) · [Français](FR-API-UO-TextPrint) · [Italiano](IT-API-UO-TextPrint) · [Español](ES-API-UO-TextPrint) · [繁體中文](ZH-TW-API-UO-TextPrint) · [日本語](JA-API-UO-TextPrint) · [한국어](KO-API-UO-TextPrint)

# UO.TextPrint

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.TextPrint(object? arg0);
```

Aggiunge una riga a una finestra di testo locale e la apre.

## Parametri

- `text` - Testo fino a ToString; salvato come trasmesso.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Al limite, MaxTextWindowLines=2000 rimuove le vecchie righe, quindi aggiunge testo o una riga vuota, imposta _textWindowOpen=true e mostra la finestra. Questo non è UO.Print nel registro e non è un discorso al server.
- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Aggiunge una riga a una finestra di testo locale e la apre.

```csharp
UO.TextPrint("Example");
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Al limite, MaxTextWindowLines=2000 rimuove le vecchie righe, quindi aggiunge testo o una riga vuota, imposta _textWindowOpen=true e mostra la finestra. Questo non è UO.Print nel registro e non è un discorso al server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var message = "Line 1";
    UO.TextPrint(message);
    UO.TextPrint("Line 2");
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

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
        UO.TextClear();
        UO.TextPrint("Fresh report");
        UO.TextClose();
        return null;
    }
}
```
