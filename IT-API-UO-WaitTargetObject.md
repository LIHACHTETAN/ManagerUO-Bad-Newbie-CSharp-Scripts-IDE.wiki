[Українська](API-UO-WaitTargetObject) · [Русский](RU-API-UO-WaitTargetObject) · [English](EN-API-UO-WaitTargetObject) · [Deutsch](DE-API-UO-WaitTargetObject) · [Français](FR-API-UO-WaitTargetObject) · [Italiano](IT-API-UO-WaitTargetObject) · [Español](ES-API-UO-WaitTargetObject) · [繁體中文](ZH-TW-API-UO-WaitTargetObject) · [日本語](JA-API-UO-WaitTargetObject) · [한국어](KO-API-UO-WaitTargetObject)

# UO.WaitTargetObject

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.WaitTargetObject(object? arg0);
void UO.WaitTargetObject(object? arg0, object? arg1);
```

Prepara una o due risposte serial consecutive alle visualizzazioni del server.

## Parametri

- `id` — Numero seriale/ID di un elemento o carattere, numero o stringa esadecimale/decimale, self/backpack/lasttarget/lastobject o nome salvato AddObject. Questo non è type. Prima di agire su un oggetto con nome, controlla Exists; un alias non risolto dà serial 0. Un singolo argomento specifica un obiettivo. Le forme numeriche e di stringa si aggiornano TicksTarget allo stesso modo.
- `ObjID` — Numero seriale/ID di un elemento o carattere, numero o stringa esadecimale/decimale, self/backpack/lasttarget/lastobject o nome salvato AddObject. Questo non è type. Prima di agire su un oggetto con nome, controlla Exists; un alias non risolto dà serial 0. Un singolo argomento specifica un obiettivo. Le forme numeriche e di stringa si aggiornano TicksTarget allo stesso modo.
- `id1` — Numero seriale/ID di un elemento o carattere, numero o stringa esadecimale/decimale, self/backpack/lasttarget/lastobject o nome salvato AddObject. Questo non è type. Prima di agire su un oggetto con nome, controlla Exists; un alias non risolto dà serial 0. Il primo obiettivo del modulo è con due righe.
- `id2` — Numero seriale/ID di un elemento o carattere, numero o stringa esadecimale/decimale, self/backpack/lasttarget/lastobject o nome salvato AddObject. Questo non è type. Prima di agire su un oggetto con nome, controlla Exists; un alias non risolto dà serial 0. Il secondo scopo del modulo è con due righe; si applica al successivo ambito individuale.

## Valore restituito

void - nessun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. Metadati object? per i moduli compatibili non cambia il risultato effettivo void.

## Comportamento

- La squadra prepara solo una risposta: non utilizza l'oggetto, l'abilità o l'incantesimo stesso. La successiva destinazione del server riceve la destinazione preparata durante l'elaborazione del frame client.
- Le chiamate consecutive formano una coda client comune. Gli oggetti e i target delle coordinate vengono elaborati uno alla volta; le finestre di selezione locale ClientRequest*/Info/container non lo consumano.
- CancelWaitTarget cancella la coda. TerminateAll lo pulisce completamente; l'arresto di una procedura ancora in esecuzione invalida anche le sue risposte in sospeso. Il completamento di una procedura breve normalmente non cancella il target preparato.
- L'invio di una risposta non garantisce l'azione sul server: verifica il raggio d'azione, l'accessibilità dell'oggetto, la visibilità e le regole di azione. Per controllare, usa il risultato del gioco e accedi.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Preselezionati per un'abilità: script diretto

**Parametri e flusso di esecuzione:**

- id="self" - serial del tuo personaggio. CancelWaitTarget rimuove le risposte precedentemente preparate.
- UseSkill richiede un'abilità; la vista del suo server riceve un bersaglio preparato.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### 2. Seleziona l'oggetto conosciuto tramite il numero serial - funzione script

**Parametri e flusso di esecuzione:**

- objectId - esempio serial: sostituisci con il tuo. Questo non è graphic/type.
- Qui l'obiettivo è appena stato preparato. Il passaggio successivo dello script dovrebbe richiamare un'azione che effettivamente si aspetta target.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var objectId = 0x40001234;
    if (Truth(UO.Exists(objectId)))
    {
        UO.WaitTargetObject(objectId);
        UO.Print("Object target prepared");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Due attrazioni: il primo oggetto e il secondo oggetto: la classe script

**Parametri e flusso di esecuzione:**

- sorgente e destinazione sono nomi predefiniti AddObject. GetSerial restituisce le righe corrispondenti alla forma id1/id2.
- Il primo server utilizza il primo, il secondo il secondo. Adatto solo per azioni con due mirini sequenziali; Elimina un secondo bersaglio non necessario prima di intraprendere un'altra azione.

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
        var first = UO.GetSerial("source");
        var second = UO.GetSerial("destination");
        if (Truth(UO.Exists(first)) && Truth(UO.Exists(second)))
        {
            UO.CancelWaitTarget();
            UO.WaitTargetObject(first, second);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
