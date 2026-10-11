[Українська](API-UO-SetJournalLine) · [Русский](RU-API-UO-SetJournalLine) · [English](EN-API-UO-SetJournalLine) · [Deutsch](DE-API-UO-SetJournalLine) · [Français](FR-API-UO-SetJournalLine) · [Italiano](IT-API-UO-SetJournalLine) · [Español](ES-API-UO-SetJournalLine) · [繁體中文](ZH-TW-API-UO-SetJournalLine) · [日本語](JA-API-UO-SetJournalLine) · [한국어](KO-API-UO-SetJournalLine)

# UO.SetJournalLine

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.SetJournalLine(object? arg0);
void UO.SetJournalLine(object? arg0, object? arg1);
```

Modifica il testo di una riga; una forma separata con un argomento specifica il limite inferiore della ricerca.

## Parametri

- `index` — Per modulo (indice,testo): indice corrente da 0, dove 0 è una nuova riga. Per modulo (indice): numero di vecchie righe saltate dall'inizio del buffer interno, non indice Journal; 0 rimuove la restrizione. Il limite negativo di un argomento è limitato a 0.
- `StringIndex` — Il nome dell'indice nella registrazione compatibile a due argomenti: l'indice corrente Journal da 0.
- `text` — Nuovo testo di una riga esistente, inclusa una riga vuota. Obbligatorio nel modulo di sostituzione del testo.
- `Text` - Stesso valore di testo nella registrazione compatibile.

## Valore restituito

void: nessun valore restituito. Se l'indice non è valido, la forma a due argomenti non cambia nulla. La forma con un argomento non modifica il testo.

## Comportamento

- La sostituzione è locale, non viene inviato nulla al server. I campi autore/ora vengono conservati. Un'istantanea del testo già selezionata rimane la stessa finché non viene ripetuta Journal o la ricerca.
- Il limite a un argomento è un'estensione deprecata: il numero di vecchie righe nel buffer corrente; quando i record vengono estromessi/eliminati, il loro significato cambia. Per un confine affidabile tra le azioni, usa InJournalBetweenTimes con Now().

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Segna l'ultima riga: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- 0 — nuova riga; il secondo argomento è il suo nuovo testo completo.
- Ciò modifica il buffer locale. Tra la lettura e la scrittura possono arrivare nuovi messaggi; l'indice non è costante ID.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.SetJournalLine(0, "[read] " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Sostituisci il testo con una stringa vuota - funzione script

**Parametri e flusso di esecuzione:**

- Una riga vuota sostituisce il testo, ma non rimuove la voce o il suo autore.
- L'indice non valido viene ignorato. esiste può essere true anche con text="".

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetJournalLine(0, "");
    var text = UO.Journal(0);
    var exists = UO.LineIndex() >= 0;
    UO.Print(Convert.ToString(exists));
    return null;
}
```

### 3. Rimuovi restrizione di ricerca - Classe script

**Parametri e flusso di esecuzione:**

- Un argomento 0 significa non saltare le vecchie righe; questa è un'altra forma di comando.
- Ricerca senza restrizioni e senza distinzione tra maiuscole e minuscole. Nessun testo viene sostituito da questo modulo.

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
        UO.SetJournalLine(0);
        var found = UO.InJournal("notice", -1);
        UO.Print(Convert.ToString(found));
        return null;
    }
}
```
