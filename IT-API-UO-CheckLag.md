[Українська](API-UO-CheckLag) · [Русский](RU-API-UO-CheckLag) · [English](EN-API-UO-CheckLag) · [Deutsch](DE-API-UO-CheckLag) · [Français](FR-API-UO-CheckLag) · [Italiano](IT-API-UO-CheckLag) · [Español](ES-API-UO-CheckLag) · [繁體中文](ZH-TW-API-UO-CheckLag) · [日本語](JA-API-UO-CheckLag) · [한국어](KO-API-UO-CheckLag)

# UO.CheckLag

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? arg0);
int UO.CheckLag(object? arg0, object? arg1);
```

Controlla se è stata ricevuta una nuova risposta dal server di gioco entro il tempo assegnato. Utile prima di continuare lo script dopo un ritardo di rete.

## Parametri

- `timeout` — timeout / timeoutMS — tempo di attesa per un tentativo in millisecondi, convertito in int. Un valore negativo è limitato a zero. Con 0 si può inviare la richiesta, ma non si attende risposta; Non è un timeout infinito.
- `timeoutMS` — timeout / timeoutMS — tempo di attesa per un tentativo in millisecondi, convertito in int. Un valore negativo è limitato a zero. Con 0 si può inviare la richiesta, ma non si attende risposta; Non è un timeout infinito.
- `retries` - tentativi - Numero TOTALE di tentativi, non il numero di ripetizioni aggiuntive. Converte in int ed è limitato dal basso a uno. Ad esempio, (250, 3) - fino a tre tentativi a 250 ms; una risposta positiva completa il controllo in anticipo.

## Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - nuova risposta ricevuta; 0 (condizione non soddisfatta) - la richiesta è impossibile o il tempo limite è scaduto. Registrazione del singolo parametro object? in realtà restituisce questo int. Questo non è il valore del ping o il numero di tentativi.

## Comportamento

- CheckLag() effettua un tentativo, aspettando fino a 10000 ms. CheckLag(timeoutMS) - un tentativo con l'aspettativa specificata. CheckLag(timeout, tentativi) ripete il controllo fino all'esaurimento del successo o fino all'esaurimento del numero totale di tentativi.
- L'attesa ritarda lo script chiamante anziché confermare l'azione di gioco. Il comando non si riconnette e non modifica le impostazioni di rete. Il server potrebbe non rispondere all'eco: il guasto di per sé non dimostra che la connessione si è interrotta. La tempistica dipende anche dalla programmazione dei flussi; Non chiamare il controllo attivo su ogni frame. L'arresto dello script interrompe l'attesa.
- [UO.GetPing](IT-API-UO-GetPing) · [UO.CheckLag](IT-API-UO-CheckLag) · [UO.IsOnline](IT-API-UO-IsOnline)

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. CheckLag - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Un modulo senza parametri può attendere fino a 10 secondi. true significa una nuova risposta eco. Nascondersi viene richiamato da un comando separato e può essere ignorato dalle meccaniche di gioco.

```csharp
if (Truth(Truth(UO.CheckLag()) == true))
{
    UO.UseSkill("Hiding");
}
else
{
    UO.Print("No fresh server response");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. CheckLag — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- 250 — in attesa di un tentativo, 3 — tentativi totali. In caso di successo, non verranno effettuati ulteriori tentativi; con 0 lo script non prosegue. Questa non è una misurazione del ping 250 ms o tre ripetizioni aggiuntive.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var responsive = UO.CheckLag(250, 3);
    if (Truth(responsive == 0))
    {
        UO.Print("No response after the allowed attempts");
        return null;
    }

    UO.Print("Fresh response received; the script can continue");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. CheckLag - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- CanContinue(timeoutMs, tentativi) controlla prima UO.IsOnline, quindi l'ultima risposta. false e 0 sono equivalenti per questo predicato. I tentativi 500 ms e 2 sono specificati separatamente; La funzione non attiva la riconnessione automatica.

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
        if (!(Truth(CanContinue(500, 2))))
        {
            return null;
        }

        UO.UseSkill("Hiding");
        return null;
    }

    dynamic CanContinue(dynamic timeoutMs, dynamic attempts)
    {
        if (Truth(Truth(UO.IsOnline()) == false))
        {
            return false;
        }

        return Truth(Truth(UO.CheckLag(timeoutMs, attempts)) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
