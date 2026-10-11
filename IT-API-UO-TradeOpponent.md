[Українська](API-UO-TradeOpponent) · [Русский](RU-API-UO-TradeOpponent) · [English](EN-API-UO-TradeOpponent) · [Deutsch](DE-API-UO-TradeOpponent) · [Français](FR-API-UO-TradeOpponent) · [Italiano](IT-API-UO-TradeOpponent) · [Español](ES-API-UO-TradeOpponent) · [繁體中文](ZH-TW-API-UO-TradeOpponent) · [日本語](JA-API-UO-TradeOpponent) · [한국어](KO-API-UO-TradeOpponent)

# UO.TradeOpponent

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.TradeOpponent(object? arg0);
```

Restituisce serial del contenitore partner come stringa esadecimale; questo non è un carattere ID.

## Parametri

- `windowIndex` — Numero intero: indice della finestra corrente da 0 a TradeCount()-1. Un indice negativo o mancante produce un risultato vuoto. Questo non è serial.

## Valore restituito

string: esadecimale serial del contenitore ID2 di qualcun altro; "0x00000000" se non è presente alcuna finestra. Per un carattere ID, utilizza GetTradeOpponent(indice + 1).

## Comportamento

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade finestre numeriche con 1; TradeContainer/TradeOpponent/TradeName e tutte le forme di TradeCheck - da 0. Questa è un'ovvia compatibilità di questo client: i libri di riferimento esterni per motori diversi utilizzano punti di riferimento diversi.
- La lettura viene eseguita sul thread di gioco utilizzando finestre live del mondo attuale. Le finestre chiuse non contano. Le chiamate di lettura non inviano pacchetti e non attendono una risposta. L'ordine di UI può cambiare quando si apre, si chiude e si sposta la finestra verso l'alto; il numero non è un identificatore permanente.
- ConfirmTrade e il suo record TradeCheck inviano il pacchetto solo quando cambia il consenso. Il consenso di qualcun altro è determinato dal server. CancelTrade invia la cancellazione una volta. 1/true è lo stato/l'elaborazione locale e non una garanzia di completamento dello scambio. I nomi ed entrambi gli accordi non dimostrano che la composizione delle voci non sia cambiata.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Lettura o azione diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata viene effettuata una volta, il risultato viene memorizzato in valore/risultato. 0 è il primo indice, 1 è il primo numero (vedi la sintassi di questo comando). HEX mostra il numerico serial; Convert.ToString — numero o stringa.

```csharp
var value = UO.TradeOpponent(0);
UO.Print(Convert.ToString(value));
```

### 2. Altri script e opzioni - Funzione script

**Parametri e flusso di esecuzione:**

- totale: istantanea del numero di finestre; indice - indice/numero corrente. L'esempio di enumerazione non conferma nulla. In GetTradeContainer due chiamate leggono il proprio contenitore (1) e quello di qualcun altro (2) della prima finestra (1).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeOpponent(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

### 3. Assistente completo con tutte le funzionalità - Classe di script

**Parametri e flusso di esecuzione:**

- L'aiutante viene fornito per intero e viene effettivamente chiamato da Main. I controlli Range/ID riducono il rischio di errore, ma più chiamate non sono atomiche: la finestra può cambiare tra di loro. Per l'azione expectedPartner: carattere serial salvato; questa non è una revisione del prezzo o del contenuto dello scambio.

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
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "0x00000000";
        }

        return UO.TradeOpponent(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
