[Українська](API-UO-Connect) · [Русский](RU-API-UO-Connect) · [English](EN-API-UO-Connect) · [Deutsch](DE-API-UO-Connect) · [Français](FR-API-UO-Connect) · [Italiano](IT-API-UO-Connect) · [Español](ES-API-UO-Connect) · [繁體中文](ZH-TW-API-UO-Connect) · [日本語](JA-API-UO-Connect) · [한국어](KO-API-UO-Connect)

# UO.Connect

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Connect();
```

Richiede la connessione o la riconnessione della sessione client corrente.

## Parametri

Non ci sono parametri.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- In una sessione manager, chiama SessionControl.RequestConnect. Nel client autonomo, la connessione attiva/preparata viene lasciata invariata.
- Per GameScene prevede una riconnessione salvata per non cambiare scena durante il suo Aggiornamento. LoginScene utilizza l'account corrente e la password salvata, attiva la riconnessione e chiama Connect con il frammento/personaggio ricordato anche quando la riconnessione automatica è disattivata.
- La squadra non aspetta di entrare nel mondo. Controllare UO.Connected dopo un'attesa separata se ulteriori azioni richiedono una connessione.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Connect");
UO.Connect();
```

### 1. Connetti: script diretto

**Parametri e flusso di esecuzione:**

- La chiamata avvia solo una connessione.

```csharp
UO.Connect();
```

### 2. Connetti quando non c'è connessione - funzione script

**Parametri e flusso di esecuzione:**

- La verifica può evitare una nuova richiesta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Connected())))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Controlla lo stato più tardi - Classe di script

**Parametri e flusso di esecuzione:**

- L'attesa 1000 ms non garantisce l'ingresso; l'output mostra il flag corrente effettivo.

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
        UO.Connect();
        await Delay(1000);
        UO.Print(Convert.ToString(UO.Connected()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

### `UO.Connect()` — `UO.Connect()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-6#helper-683a7c75997f0e48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConnectClient`](IT-Runtime-Helpers-0#helper-0b7b94537669ae8f): `bridge.ConnectClient()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
