[Українська](API-UO-UOSayColor) · [Русский](RU-API-UO-UOSayColor) · [English](EN-API-UO-UOSayColor) · [Deutsch](DE-API-UO-UOSayColor) · [Français](FR-API-UO-UOSayColor) · [Italiano](IT-API-UO-UOSayColor) · [Español](ES-API-UO-UOSayColor) · [繁體中文](ZH-TW-API-UO-UOSayColor) · [日本語](JA-API-UO-UOSayColor) · [한국어](KO-API-UO-UOSayColor)

# UO.UOSayColor

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.UOSayColor(object? arg0, object? arg1);
```

Invia il normale discorso del personaggio al server: ad esempio, un indirizzo a un banchiere o un comando a un animale domestico.

## Parametri

- `Color` - UO hue, non RGB. Numero o stringa esadecimale; il bridge utilizza i bit bassi 16. Da non confondere con graphic/type. 0x0044 nell'esempio è il hue selezionato. Per la versione del protocollo 2.0.0 e successive, il client invia la sintesi vocale Unicode; per il più grande - discorso ASCII. Il nome SayU non forza il vecchio protocollo su Unicode. Senza un colore evidente, viene preso SpeechHue del profilo; Anche 0xFFFF in UO.UOSayColor seleziona questo colore. Il testo viene inviato al server, ma lo script non lo esegue come codice.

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
    UO.UOSayColor("bank", 0x0044);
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
        UO.UOSayColor(petName + " follow me", 0x0044);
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

        UO.UOSayColor("bank", 0x0044);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
