[Українська](API-UO-Ignore) · [Русский](RU-API-UO-Ignore) · [English](EN-API-UO-Ignore) · [Deutsch](DE-API-UO-Ignore) · [Français](FR-API-UO-Ignore) · [Italiano](IT-API-UO-Ignore) · [Español](ES-API-UO-Ignore) · [繁體中文](ZH-TW-API-UO-Ignore) · [日本語](JA-API-UO-Ignore) · [한국어](KO-API-UO-Ignore)

# UO.Ignore

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Ignore(object? arg0);
void UO.Ignore(object? arg0, object? arg1);
```

Aggiunge o rimuove serial dalla normale lista di ricerca ignorata.

## Parametri

- `id` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `ObjID` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `stateValue` — Modalità opzionale. Il numero 0 si spegne, un numero diverso da zero si accende. Le righe "off", "false" (senza distinzione tra maiuscole e minuscole) ed esattamente "0" sono disattivate; qualsiasi altra riga include. Senza un argomento mode: aggiungi.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Ignore(id) chiama bridge.Ignore(serial), che aggiunge serial a State.IgnoredSerials. Ignore(id,stateValue) seleziona Ignore o Unignore. Qualsiasi stringa non vuota non può essere considerata vera: le parole di escape elencate vengono elaborate separatamente.
- Questo è un filtro di ricerca, non nasconde o elimina un oggetto. I filtri con nome di tipo AddIgnoreList sono memorizzati separatamente.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Aggiunge o rimuove serial dalla normale lista di ricerca ignorata.

```csharp
UO.Ignore("lasttarget");
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Ignore(id) chiama bridge.Ignore(serial), che aggiunge serial a State.IgnoredSerials. Ignore(id,stateValue) seleziona Ignore o Unignore. Qualsiasi stringa non vuota non può essere considerata vera: le parole di escape elencate vengono elaborate separatamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Ignore("lasttarget", "off");
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Questo è un filtro di ricerca, non nasconde o elimina un oggetto. I filtri con nome di tipo AddIgnoreList sono memorizzati separatamente.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Ignore(id, 1);
            UO.Print(UO.GetIgnoreList());
            UO.Ignore(id, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
