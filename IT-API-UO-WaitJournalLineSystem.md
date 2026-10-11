[Українська](API-UO-WaitJournalLineSystem) · [Русский](RU-API-UO-WaitJournalLineSystem) · [English](EN-API-UO-WaitJournalLineSystem) · [Deutsch](DE-API-UO-WaitJournalLineSystem) · [Français](FR-API-UO-WaitJournalLineSystem) · [Italiano](IT-API-UO-WaitJournalLineSystem) · [Español](ES-API-UO-WaitJournalLineSystem) · [繁體中文](ZH-TW-API-UO-WaitJournalLineSystem) · [日本語](JA-API-UO-WaitJournalLineSystem) · [한국어](KO-API-UO-WaitJournalLineSystem)

# UO.WaitJournalLineSystem

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.WaitJournalLineSystem(object? arg0, object? arg1, object? arg2);
```

Attende un messaggio opportuno con il nome dell'autore System.

## Parametri

- `StartTime` - Etichetta di inizio richiesta: int Now() in millisecondi, 0 - inizio dell'esecuzione. È accettata anche la data double OLE da LineTime (date moderne 20000…100000 giorni). Gli interi 20000…100000 sono sempre millisecondi, non una data. Non comunicare l'età dell'iscrizione.
- `Convert.ToString` — La sottostringa cercata o diverse alternative tramite |, ad esempio successo|non riuscita. Gli spazi ai bordi di ciascuna alternativa vengono rimossi, le alternative vuote vengono saltate. Questo è testo semplice, non un'espressione regolare. Utilizza un modello non vuoto. Ricerca senza distinzione tra maiuscole e minuscole.
- `MaxWaitTimeMS` - Timeout int obbligatorio in millisecondi; un valore positivo limita l'attesa, 0 significa attesa senza limite. I valori negativi sono limitati a 0. L'arresto dello script interrompe l'attesa.

## Valore restituito

bool - true se viene trovato il testo, false se c'è un timeout positivo senza corrispondenza. Questo non è un indice o una quantità. I valori booleani possono anche essere visualizzati come 1/0 nello script.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salva il testo e i campi di una singola voce nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Il limite iniziale è fisso quando viene chiamato, il polling avviene circa ogni 25 ms. L'anticipazione in sé non attiva l'abilità o l'oggetto. LineCount after wait si riferisce all'ultima ricerca.
- In questo adattamento, System è identificato dal nome dell'autore, senza distinzione tra maiuscole e minuscole; Il team collabora con la rivista generale ClassicUO.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. In attesa dopo un'etichetta salvata - script diretto

**Parametri e flusso di esecuzione:**

- iniziato: il limite prima di aspettare. 3000: attesa massima in millisecondi. Il modello contiene due risultati.
- false: il testo non è stato trovato entro questo periodo; il server avrebbe potuto utilizzare una formulazione diversa.

```csharp
var started = Now();
var found = UO.WaitJournalLineSystem(started, "success|failed", 3000);
if (Truth(found))
{
    UO.Print(UO.GetFoundedText());
}
else
{
    UO.Print("Timeout");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Breve controllo dall'inizio dell'esecuzione - funzione script

**Parametri e flusso di esecuzione:**

- 0 - avvio del runtime, non disabilitazione del timeout. 100 - timeout.
- La riga trovata potrebbe già essere nel registro prima della chiamata.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitJournalLineSystem(0, "notice", 100)))
    {
        var author = UO.LineName();
        UO.Print(author);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Confine del calendario della riga selezionata - Classe di script

**Parametri e flusso di esecuzione:**

- stamp salva double LineTime senza Convert.ToInt32/Convert.ToString: questa è una data di calendario, non Adesso(). 1500 — millisecondi di attesa.
- Il confine è attivato. La stringa selezionata stessa potrebbe essere adatta se contiene una risposta.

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
        var text = UO.Journal(0);
        if (Truth(UO.LineIndex() >= 0))
        {
            var stamp = UO.LineTime();
            var found = UO.WaitJournalLineSystem(stamp, "response", 1500);
            UO.Print(Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
