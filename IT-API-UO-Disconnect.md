[Українська](API-UO-Disconnect) · [Русский](RU-API-UO-Disconnect) · [English](EN-API-UO-Disconnect) · [Deutsch](DE-API-UO-Disconnect) · [Français](FR-API-UO-Disconnect) · [Italiano](IT-API-UO-Disconnect) · [Español](ES-API-UO-Disconnect) · [繁體中文](ZH-TW-API-UO-Disconnect) · [日本語](JA-API-UO-Disconnect) · [한국어](KO-API-UO-Disconnect)

# UO.Disconnect

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Disconnect();
```

Disconnette il trasporto client corrente o installato e prepara gli script per la riconnessione.

## Parametri

Non ci sono parametri.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- Se la riconnessione automatica è disattivata, BeginScriptControlledDisconnect salva l'operatore che effettua la chiamata per UO.Connect successivo. La sessione del manager riceve RequestDisconnect.
- Il client autonomo chiama Socket.Disconnect e PrepareForReconnect. Quando la riconnessione globale è abilitata, pianifica esplicitamente la transizione della scena salvata. In LoginScene cancella il popup e restituisce Main.
- Il ritorno a void non riporta il risultato della riconnessione. Lo stato della connessione viene letto separatamente; Le impostazioni di riconnessione automatica possono avviare un nuovo accesso.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Disconnect");
UO.Disconnect();
```

### 1. Disconnetti sessione - script diretto

**Parametri e flusso di esecuzione:**

- Il comando annulla sia il trasporto attivo che quello installato.

```csharp
UO.Disconnect();
```

### 2. Riconnessione esplicita - funzione script

**Parametri e flusso di esecuzione:**

- Con AR disattivato, l'operatore chiamante può raggiungere Connect da solo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Disconnect();
    await Delay(1000);
    UO.Connect();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Disabilita solo la sessione connessa - classe script

**Parametri e flusso di esecuzione:**

- La condizione utilizza un flag locale per la sessione corrente.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.Connected()))
        {
            UO.Disconnect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

### `UO.Disconnect()` — `UO.Disconnect()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-A#helper-aa5e997230af991e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DisconnectClient`](IT-Runtime-Helpers-2#helper-2a4afc6277ef0107): `bridge.DisconnectClient()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
