[Українська](API-UO-GlobalChatChannelsList) · [Русский](RU-API-UO-GlobalChatChannelsList) · [English](EN-API-UO-GlobalChatChannelsList) · [Deutsch](DE-API-UO-GlobalChatChannelsList) · [Français](FR-API-UO-GlobalChatChannelsList) · [Italiano](IT-API-UO-GlobalChatChannelsList) · [Español](ES-API-UO-GlobalChatChannelsList) · [繁體中文](ZH-TW-API-UO-GlobalChatChannelsList) · [日本語](JA-API-UO-GlobalChatChannelsList) · [한국어](KO-API-UO-GlobalChatChannelsList)

# UO.GlobalChatChannelsList

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GlobalChatChannelsList();
```

Il bridge restituisce ChatManager.Channels.Keys.OrderBy(nome => nome).

## Parametri

Non ci sono parametri.

## Valore restituito

Matrice di stringhe di nomi di canale, ordinate per nome. Una tabella locale vuota produce un array vuoto.

## Comportamento

- Il bridge restituisce ChatManager.Channels.Keys.OrderBy(nome => nome). L'elenco è noto al client e potrebbe non essere completo fino all'aggiornamento del server.
- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il bridge restituisce ChatManager.Channels.Keys.OrderBy(nome => nome).

```csharp
var channels = UO.GlobalChatChannelsList();
UO.Print(UO.GetArrayLength(channels));
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Il bridge restituisce ChatManager.Channels.Keys.OrderBy(nome => nome). L'elenco è noto al client e potrebbe non essere completo fino all'aggiornamento del server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var channels = UO.GlobalChatChannelsList();
    if (Truth(UO.GetArrayLength(channels) > 0))
    {
        UO.Print(channels[0]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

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
        var before = UO.GlobalChatChannelsList();
        UO.Wait(500);
        var after = UO.GlobalChatChannelsList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
