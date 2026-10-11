[Українська](API-UO-TradeCheck) · [Русский](RU-API-UO-TradeCheck) · [English](EN-API-UO-TradeCheck) · [Deutsch](DE-API-UO-TradeCheck) · [Français](FR-API-UO-TradeCheck) · [Italiano](IT-API-UO-TradeCheck) · [Español](ES-API-UO-TradeCheck) · [繁體中文](ZH-TW-API-UO-TradeCheck) · [日本語](JA-API-UO-TradeCheck) · [한국어](KO-API-UO-TradeCheck)

# UO.TradeCheck

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.TradeCheck(object? arg0);
dynamic UO.TradeCheck(object? arg0, object? arg1);
int UO.TradeCheck(object? arg0, object? arg1, object? arg2);
```

Legge i flag di consenso; il modulo a tre parametri modifica anche la propria casella di controllo.

## Parametri

- `windowIndex` — Numero intero: indice della finestra corrente da 0 a TradeCount()-1. Un indice negativo o mancante produce un risultato vuoto. Questo non è serial.
- `TradeNum` — Numero intero: indice della finestra corrente da 0 a TradeCount()-1. Un indice negativo o mancante produce un risultato vuoto. Questo non è serial.
- `Num` - Solo forma a due parametri: 1 - bandiera propria, 2 - bandiera del partner; altri significati danno 0. TradeNum qui inizia con 0.
- `checkbox` — Solo forma a tre parametri: 0 — la tua bandiera, 1 — quella del tuo partner. La bandiera di qualcun altro viene solo letta; un altro significato è dato da 0.
- `stateValue` — Solo con checkbox=0: 0/false rimuove il consenso, qualsiasi numero diverso da zero/true lo include. Se checkbox=1 il valore viene ignorato.

## Valore restituito

int: 1 (condizione soddisfatta) - la casella di controllo selezionata è selezionata; 0 (condizione non soddisfatta) - rimossa, manca la finestra o il lato è errato. Il modulo di registrazione restituisce lo stato anziché l'indicazione di una transazione andata a buon fine: deselezionando la casella di controllo si restituisce 0.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

## Comportamento

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade finestre numeriche con 1; TradeContainer/TradeOpponent/TradeName e tutte le forme di TradeCheck - da 0. Questa è un'ovvia compatibilità di questo client: i libri di riferimento esterni per motori diversi utilizzano punti di riferimento diversi.
- La lettura viene eseguita sul thread di gioco utilizzando finestre live del mondo attuale. Le finestre chiuse non contano. Le chiamate di lettura non inviano pacchetti e non attendono una risposta. L'ordine di UI può cambiare quando si apre, si chiude e si sposta la finestra verso l'alto; il numero non è un identificatore permanente.
- ConfirmTrade e il suo record TradeCheck inviano il pacchetto solo quando cambia il consenso. Il consenso di qualcun altro è determinato dal server. CancelTrade invia la cancellazione una volta. 1/true è lo stato/l'elaborazione locale e non una garanzia di completamento dello scambio. I nomi ed entrambi gli accordi non dimostrano che la composizione delle voci non sia cambiata.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Lettura o azione diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- UO.TradeCheck(0) e UO.TradeCheck(0,1) leggono il loro accordo della prima finestra; UO.TradeCheck(0,2) - di qualcun altro. Non c'è registrazione e nessuna conferma automatica.

```csharp
var own = UO.TradeCheck(0);
var sameOwn = UO.TradeCheck(0, 1);
var other = UO.TradeCheck(0, 2);
UO.Print(Convert.ToString(own) + "/" + Convert.ToString(sameOwn) + "/" + Convert.ToString(other));
```

### 2. Altri script e opzioni - Funzione script

**Parametri e flusso di esecuzione:**

- UO.TradeCheck(0,0,false) revoca il proprio consenso. UO.TradeCheck(0,1,false) legge solo il consenso del partner: false non può cambiare la posizione di qualcun altro. Ci aspettiamo il risultato 0 dopo il ritiro.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cleared = UO.TradeCheck(0, 0, false);
    var other = UO.TradeCheck(0, 1, false);
    UO.Print(Convert.ToString(cleared) + "/" + Convert.ToString(other));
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
        var accepted = BothAccepted(0);
        if (Truth(Truth(accepted) == true))
        {
            UO.Print("Both boxes are checked; server completion is not known");
        }

        return null;
    }

    dynamic BothAccepted(dynamic index)
    {
        if (Truth(index < 0) || Truth(index >= UO.TradeCount()))
        {
            return false;
        }

        var own = UO.TradeCheck(index, 1);
        var other = UO.TradeCheck(index, 2);
        return Truth(Truth(own) == true) && Truth(Truth(other) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
