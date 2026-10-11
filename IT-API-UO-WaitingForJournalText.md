[Українська](API-UO-WaitingForJournalText) · [Русский](RU-API-UO-WaitingForJournalText) · [English](EN-API-UO-WaitingForJournalText) · [Deutsch](DE-API-UO-WaitingForJournalText) · [Français](FR-API-UO-WaitingForJournalText) · [Italiano](IT-API-UO-WaitingForJournalText) · [Español](ES-API-UO-WaitingForJournalText) · [繁體中文](ZH-TW-API-UO-WaitingForJournalText) · [日本語](JA-API-UO-WaitingForJournalText) · [한국어](KO-API-UO-WaitingForJournalText)

# UO.WaitingForJournalText

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2);
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

È previsto testo con modalità di confronto aggiuntive e lancio di abilità/oggetti opzionali.

## Parametri

- `startTime` — Etichetta obbligatoria Now(), int millisecondi dall'inizio del runtime. Vengono controllate le righe con etichetta non inferiore a startTime; 0 include voci con etichetta zero.
- `maxDelay` - Attesa massima obbligatoria in millisecondi. 0 e valori negativi indicano un passaggio immediato anziché un'attesa infinita.
- `text` — La sottostringa cercata o diverse alternative tramite |, ad esempio successo|non riuscita. Gli spazi ai bordi di ciascuna alternativa vengono rimossi, le alternative vuote vengono saltate. Questo è testo semplice, non un'espressione regolare. Utilizza un modello non vuoto.
- `equals` - Opzionale int: 0 (predefinito) - sottostringa; valore diverso da zero: tutto il testo deve corrispondere a un'alternativa.
- `ignoreCase` - Opzionale int: 0 (predefinito) - con distinzione tra maiuscole e minuscole; diverso da zero: ignora.
- `skillNameOrObjectId` - Abilità opzionale per nome, serial/stringa esadecimale o alias oggetto risolvibile. Prima viene riconosciuto il nome dell'abilità, altrimenti viene utilizzato l'oggetto. 0/linea vuota disabilita l'azione. L'abilità/oggetto viene attivato una volta prima della ricerca.

## Valore restituito

void - nessun valore restituito, non assegnare la chiamata a una variabile. Una volta completato, GetFoundedTextIndex >= 0 significa che la voce selezionata è ancora disponibile; -1 - non trovato/record eliminato. GetFoundedTextID mostra l'alternativa corrispondente solo se la selezione ha successo.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salva il testo e i campi di una singola voce nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Interrogazione con pausa fino a 25 ms; l'interruzione dello script lo interrompe. Un elenco vuoto di alternative non trova il testo. Per il risultato bool, utilizzare WaitJournalLine con i propri parametri e il significato di un timeout pari a zero.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. È prevista una sottostringa: script diretto

**Parametri e flusso di esecuzione:**

- startTime — segna prima di attendere; maxDelay=2000ms; confronto di sottostringhe con distinzione tra maiuscole e minuscole.
- Il comando non restituisce true/false: la voce selezionata viene controllata.

```csharp
var started = Now();
UO.WaitingForJournalText(started, 2000, "notice");
if (Truth(UO.GetFoundedTextIndex() >= 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Corrispondenza esatta senza maiuscole e minuscole - funzione script

**Parametri e flusso di esecuzione:**

- startTime=0; maxDelay=0 - un passaggio. è uguale a = 1 — tutto il testo, ignoreCase=1 — nessun caso.
- Viene visualizzato il numero alternativo 0 o 1; una lunga riga con parole aggiuntive non funzionerà.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitingForJournalText(0, 0, "success|failed", 1, 1);
    if (Truth(UO.GetFoundedTextIndex() >= 0))
    {
        UO.Print(Convert.ToString(UO.GetFoundedTextID()));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Esegui l'abilità e aspettati il ​​risultato: classe di script

**Parametri e flusso di esecuzione:**

- Il sesto argomento di Nascondersi esegue l'abilità una volta. equals=0 — sottostringa, ignoreCase=1 — nessun caso.
- Le parole nascosto/fallito sono esempi, sostituiscile con il testo del tuo server. Invece di una competenza, puoi specificare serial o lastobject per utilizzare l'oggetto.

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
        var started = Now();
        UO.WaitingForJournalText(started, 3000, "hidden|failed", 0, 1, "Hiding");
        if (Truth(UO.GetFoundedTextIndex() >= 0))
        {
            UO.Print(UO.GetFoundedText());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
