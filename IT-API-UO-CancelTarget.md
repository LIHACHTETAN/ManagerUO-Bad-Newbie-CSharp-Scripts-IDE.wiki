[Українська](API-UO-CancelTarget) · [Русский](RU-API-UO-CancelTarget) · [English](EN-API-UO-CancelTarget) · [Deutsch](DE-API-UO-CancelTarget) · [Français](FR-API-UO-CancelTarget) · [Italiano](IT-API-UO-CancelTarget) · [Español](ES-API-UO-CancelTarget) · [繁體中文](ZH-TW-API-UO-CancelTarget) · [日本語](JA-API-UO-CancelTarget) · [한국어](KO-API-UO-CancelTarget)

# UO.CancelTarget

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.CancelTarget();
```

Annulla il cursore attivo e cancella le risposte preparate del mirino.

## Parametri

Non ci sono parametri.

## Valore restituito

void - nessun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. Metadati object? per i moduli compatibili non cambia il risultato effettivo void.

## Comportamento

- Le risposte già inviate al server non vengono richiamate.
- La destinazione della richiamata locale viene annullata; Per una destinazione del server attiva, viene inviato un annullamento della destinazione.
- La coda è comune al client: il suo svuotamento vale per le risposte predisposte di tutte le procedure.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.CancelTarget");
UO.CancelTarget();
```

### 1. Impreparato: script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti.
- La risposta in sospeso a self viene eliminata.

```csharp
UO.WaitTargetSelf();
UO.CancelTarget();
```

### 2. Sostituisci un punto preparato in precedenza - funzione script

**Parametri e flusso di esecuzione:**

- 1445/1690/0 è un esempio di un nuovo punto nel mondo.
- Le vecchie risposte vengono rimosse prima di impostare un nuovo obiettivo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

### 3. Rifiuta dopo il timeout - classe di script

**Parametri e flusso di esecuzione:**

- UO.Wait=1000 ms è una limitazione di questo esempio.
- Viene controllata la coda rimanente, non il successo dell'abilità. Se non è presente il mirino del server, il successivo comando esterno non riceverà la vecchia risposta.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

### `UO.CancelTarget()` — `UO.CancelTarget()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](IT-Runtime-Helpers-1#helper-114c01138961e82b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWaitTargetQueue`](IT-Runtime-Helpers-6#helper-645bfb722a27829f): `bridge.GetWaitTargetQueue()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`](IT-Runtime-Helpers-A#helper-a46e9004df627c9d): `bridge.IsTargeting()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](IT-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Targeting cancelled")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void CancelTarget()

        {

            var waitTargetQueue = bridge.GetWaitTargetQueue();

            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)

            {

                bridge.CancelTarget();

                SystemMessage("Targeting cancelled");

            }

            else

                SystemMessage("Error: no target to cancel");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
