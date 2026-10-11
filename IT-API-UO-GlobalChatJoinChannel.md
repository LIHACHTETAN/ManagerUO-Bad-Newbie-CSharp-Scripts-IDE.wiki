[Українська](API-UO-GlobalChatJoinChannel) · [Русский](RU-API-UO-GlobalChatJoinChannel) · [English](EN-API-UO-GlobalChatJoinChannel) · [Deutsch](DE-API-UO-GlobalChatJoinChannel) · [Français](FR-API-UO-GlobalChatJoinChannel) · [Italiano](IT-API-UO-GlobalChatJoinChannel) · [Español](ES-API-UO-GlobalChatJoinChannel) · [繁體中文](ZH-TW-API-UO-GlobalChatJoinChannel) · [日本語](JA-API-UO-GlobalChatJoinChannel) · [한국어](KO-API-UO-GlobalChatJoinChannel)

# UO.GlobalChatJoinChannel

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.GlobalChatJoinChannel(object? arg0);
```

Richiede l'ingresso nel canale di chat globale.

## Parametri

- `ChName` - Testo fino a ToString; salvato come trasmesso.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Invia un Send_ChatJoinCommand con il nome del canale specificato. La presenza di un canale e il permesso di accesso sono determinati dal server. Il nome del canale attivo locale viene letto separatamente.
- Bridge invia la richiesta sullo streaming del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede l'ingresso nel canale di chat globale.

```csharp
UO.GlobalChatJoinChannel("General");
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Invia un Send_ChatJoinCommand con il nome del canale specificato. La presenza di un canale e il permesso di accesso sono determinati dal server. Il nome del canale attivo locale viene letto separatamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var message = "General";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatJoinChannel(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Bridge invia la richiesta sullo streaming del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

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
        SendText("General");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatJoinChannel(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
