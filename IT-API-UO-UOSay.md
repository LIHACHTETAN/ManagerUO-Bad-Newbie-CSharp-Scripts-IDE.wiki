[Українська](API-UO-UOSay) · [Русский](RU-API-UO-UOSay) · [English](EN-API-UO-UOSay) · [Deutsch](DE-API-UO-UOSay) · [Français](FR-API-UO-UOSay) · [Italiano](IT-API-UO-UOSay) · [Español](ES-API-UO-UOSay) · [繁體中文](ZH-TW-API-UO-UOSay) · [日本語](JA-API-UO-UOSay) · [한국어](KO-API-UO-UOSay)

# UO.UOSay

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.UOSay(object? arg0);
```

Invia il normale discorso del personaggio al server: ad esempio, un indirizzo a un banchiere o un comando a un animale domestico.

## Parametri

## Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

## Comportamento

- Per la versione del protocollo 2.0.0 e successive, il client invia la sintesi vocale Unicode; per il più grande - discorso ASCII. Il nome SayU non forza il vecchio protocollo su Unicode. Senza un colore esplicito, viene preso SpeechHue del profilo; Anche 0xFFFF in UO.UOSayColor seleziona questo colore. Il testo viene inviato al server, ma lo script non lo esegue come codice.
- [UO.Print](IT-API-UO-Print) · [UO.CharPrint](IT-API-UO-CharPrint) · [UO.Say](IT-API-UO-Say) · [UO.ConColor](IT-API-UO-ConColor)

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Contatta un banchiere - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Connected viene controllato prima della spedizione. bank è una frase, non il nome API. Per aprire una banca solitamente è necessario un NPC adatto nelle vicinanze; se il server utilizza una frase diversa, sostituiscila.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSay("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Comando ad un animale domestico selezionato per nome - funzione script

**Parametri e flusso di esecuzione:**

- petName è il nome del tuo animale domestico, qui Shadow. Costituisce una riga: Shadow follow me. Questo è un ordine per il tuo animale domestico di seguirti, invece di UO.Follow, che muove il tuo personaggio.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSay(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Chiedi alla banca solo quando sovraccarico - classe script

**Parametri e flusso di esecuzione:**

- RequestBankIfHeavy controlla la connessione e il peso massimo positivo affidabile. Solo quando sovraccarico invia bank e restituisce 1 come segno di richiesta inviata. 0: richiesta non inviata. Questo risultato appartiene all'assistente, non al comando vocale.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSay("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
