[Українська](API-UO-PartyPrivateMessageTo) · [Русский](RU-API-UO-PartyPrivateMessageTo) · [English](EN-API-UO-PartyPrivateMessageTo) · [Deutsch](DE-API-UO-PartyPrivateMessageTo) · [Français](FR-API-UO-PartyPrivateMessageTo) · [Italiano](IT-API-UO-PartyPrivateMessageTo) · [Español](ES-API-UO-PartyPrivateMessageTo) · [繁體中文](ZH-TW-API-UO-PartyPrivateMessageTo) · [日本語](JA-API-UO-PartyPrivateMessageTo) · [한국어](KO-API-UO-PartyPrivateMessageTo)

# UO.PartyPrivateMessageTo

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.PartyPrivateMessageTo(object? arg0, object? arg1);
```

Invia un messaggio privato a un membro del gruppo.

## Parametri

- `ObjID` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `Msg` - Testo fino a ToString; salvato come trasmesso.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- PartySay ottiene Testo(1) e Arg(0); GameActions.SayParty(testo, serial) indirizza il messaggio al serial trasmesso. L'ordine è prima ObjID, poi Msg.
- Bridge invia la richiesta sullo streaming del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Invia un messaggio privato a un membro del gruppo.

```csharp
UO.PartyPrivateMessageTo("lasttarget", "Ready");
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- PartySay ottiene Testo(1) e Arg(0); GameActions.SayParty(testo, serial) indirizza il messaggio al serial trasmesso. L'ordine è prima ObjID, poi Msg.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        UO.PartyPrivateMessageTo(id, "Ready");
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
        SendPartyMessage(UO.GetSerial("lasttarget"), "Ready");
        return null;
    }

    void SendPartyMessage(dynamic id, dynamic message)
    {
        if (Truth(id != "0x00000000") && Truth(Len(message) > 0))
        {
            UO.PartyPrivateMessageTo(id, message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
