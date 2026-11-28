[Українська](API-UO-Connected) · [Русский](RU-API-UO-Connected) · [English](EN-API-UO-Connected) · [Deutsch](DE-API-UO-Connected) · [Français](FR-API-UO-Connected) · [Italiano](IT-API-UO-Connected) · [Español](ES-API-UO-Connected) · [繁體中文](ZH-TW-API-UO-Connected) · [日本語](JA-API-UO-Connected) · [한국어](KO-API-UO-Connected)

# UO.Connected

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.Connected();
```

Controlla se la sessione corrente è nel mondo di gioco e se la sua connessione di gioco è aperta. Utilizzare prima di un'azione del personaggio o mentre si attende l'ingresso.

## Parametri

Non ci sono parametri.

## Valore restituito

int. 1 - c'è un giocatore, una carta caricata e una presa di gioco attiva contemporaneamente; altrimenti 0. Una finestra client aperta, un elenco di caratteri o una connessione TCP in fase di accesso non significa 1. Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

## Comportamento

- Non ci sono parametri: serial, type, nome del carattere e IP non possono essere trasferiti. UO.Online(), UO.Connected() e UO.IsOnline() controllano la stessa cosa. Questo è lo stato del proprietario della sessione specificata, non di un altro profilo manager.
- Il comando legge solo lo stato locale. Non invia ping, non si connette, non si ferma e non controlla la disponibilità di Internet. Dopo la lettura, la connessione potrebbe cambiare; 1 non garantisce il successo dell'azione successiva.
- UO.Wait impiega millisecondi. La pausa automatica quando si perde la connessione e la pausa manuale ritardano l'esecuzione degli esempi: il controllo del timeout continuerà solo dopo la rimozione della pausa. Questi comandi non riattivano la pausa e non abilitano la riconnessione automatica.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.Connected();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

### 1. Non eseguire l'abilità di gioco offline: script diretto

**Parametri e flusso di esecuzione:**

- false è equivalente a 0. return termina Main su UseSkill. Nascondersi è l'unico parametro di UseSkill, il nome dell'abilità. Con 1 lo script chiede solo di utilizzare l'abilità; il risultato dipende dallo stato del personaggio e del server.
- Il comando legge solo lo stato locale. Non invia ping, non si connette, non si ferma e non controlla la disponibilità di Internet. Dopo la lettura, la connessione potrebbe cambiare; 1 non garantisce il successo dell'azione successiva.

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Richiedi connessione in assenza di connessione - funzione script

**Parametri e flusso di esecuzione:**

- Il confronto con 0 controlla la connessione corrente, non l'impostazione di riconnessione automatica. Connect senza argomenti utilizza le impostazioni salvate e non attende il completamento del login. La ripetizione di un comando durante un accesso già avviato non dovrebbe creare una seconda sessione.
- Il comando legge solo lo stato locale. Non invia ping, non si connette, non si ferma e non controlla la disponibilità di Internet. Dopo la lettura, la connessione potrebbe cambiare; 1 non garantisce il successo dell'azione successiva.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Attendi che il mondo sia pronto con un limite di tempo - lezione di scenario

**Parametri e flusso di esecuzione:**

- WaitForWorld(timeoutMs) è una funzione definita dall'utente completamente mostrata, non un comando integrato. 5000 — budget in ms, UO.Wait(50) — intervallo di controllo. Un valore negativo dà false; 0 consente solo un mondo già pronto. Timer misura i secondi, quindi la differenza viene moltiplicata per 1000. La pausa automatica deve essere disattivata in anticipo, altrimenti Principale esce. La funzione non richiama Connect e non cancella l'input avviato allo scadere del tempo.
- Il comando legge solo lo stato locale. Non invia ping, non si connette, non si ferma e non controlla la disponibilità di Internet. Dopo la lettura, la connessione potrebbe cambiare; 1 non garantisce il successo dell'azione successiva.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Connected())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

### `UO.Connected()` — `UO.Connected()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#helper-ecffddb947da13f9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](IT-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "connected": return new InjectionValue(bridge.IsOnline());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
