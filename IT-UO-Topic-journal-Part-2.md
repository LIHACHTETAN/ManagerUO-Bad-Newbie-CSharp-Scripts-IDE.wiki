[Українська](UO-Topic-journal-Part-2) · [Русский](RU-UO-Topic-journal-Part-2) · [English](EN-UO-Topic-journal-Part-2) · [Deutsch](DE-UO-Topic-journal-Part-2) · [Français](FR-UO-Topic-journal-Part-2) · [Italiano](IT-UO-Topic-journal-Part-2) · [Español](ES-UO-Topic-journal-Part-2) · [繁體中文](ZH-TW-UO-Topic-journal-Part-2) · [日本語](JA-UO-Topic-journal-Part-2) · [한국어](KO-UO-Topic-journal-Part-2)

# Journal — 2

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Parti del riferimento

[1](IT-UO-Topic-journal) · [2](IT-UO-Topic-journal-Part-2)

## Riferimento completo dei comandi

---

<a name="uo-waitjournalline"></a>
## UO.WaitJournalLine

[Українська](UO-Topic-journal-Part-2#uo-waitjournalline) · [Русский](RU-UO-Topic-journal-Part-2#uo-waitjournalline) · [English](EN-UO-Topic-journal-Part-2#uo-waitjournalline) · [Deutsch](DE-UO-Topic-journal-Part-2#uo-waitjournalline) · [Français](FR-UO-Topic-journal-Part-2#uo-waitjournalline) · [Italiano](IT-UO-Topic-journal-Part-2#uo-waitjournalline) · [Español](ES-UO-Topic-journal-Part-2#uo-waitjournalline) · [繁體中文](ZH-TW-UO-Topic-journal-Part-2#uo-waitjournalline) · [日本語](JA-UO-Topic-journal-Part-2#uo-waitjournalline) · [한국어](KO-UO-Topic-journal-Part-2#uo-waitjournalline)

<a name="uo-waitjournalline-firme-c"></a>
### Firme C#

```csharp
dynamic UO.WaitJournalLine(object? startTime, object? str, object? maxWaitTimeMS);
```

Attende un messaggio adatto nel registro locale.

<a name="uo-waitjournalline-parametri"></a>
### Parametri

- `startTime` - Etichetta di inizio richiesta: int Now() in millisecondi, 0 - inizio dell'esecuzione. È accettata anche la data double OLE da LineTime (date moderne 20000…100000 giorni). Gli interi 20000…100000 sono sempre millisecondi, non una data. Non comunicare l'età dell'iscrizione.
- `str` — La sottostringa cercata o diverse alternative tramite |, ad esempio successo|non riuscita. Gli spazi ai bordi di ciascuna alternativa vengono rimossi, le alternative vuote vengono saltate. Questo è testo semplice, non un'espressione regolare. Utilizza un modello non vuoto. Ricerca senza distinzione tra maiuscole e minuscole.
- `maxWaitTimeMS` - Timeout int obbligatorio in millisecondi; un valore positivo limita l'attesa, 0 significa attesa senza limite. I valori negativi sono limitati a 0. L'arresto dello script interrompe l'attesa.

<a name="uo-waitjournalline-valore-restituito"></a>
### Valore restituito

bool - true se viene trovato il testo, false se c'è un timeout positivo senza corrispondenza. Questo non è un indice o una quantità. I valori booleani possono anche essere visualizzati come 1/0 nello script.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-waitjournalline-comportamento"></a>
### Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salva il testo e i campi di una singola voce nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Attende il testo nel diario normale o di sistema. `startTime` indica da dove cercare. Il tempo limite si basa sul tempo trascorso. Gli aggiornamenti del diario risvegliano il client. Il controllo alternativo attende al massimo 25 ms e rispetta il tempo rimanente.
- Per filtrare solo le stringhe di sistema, utilizzare WaitJournalLineSystem.

<a name="uo-waitjournalline-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-waitjournalline-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.WaitJournalLine(Now(), "success|failed", 3000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-waitjournalline-1-in-attesa-dopo-unetichetta-salvata---script-diretto"></a>
#### 1. In attesa dopo un'etichetta salvata - script diretto

**Parametri e flusso di esecuzione:**

- iniziato: il limite prima di aspettare. 3000: attesa massima in millisecondi. Il modello contiene due risultati.
- false: il testo non è stato trovato entro questo periodo; il server avrebbe potuto utilizzare una formulazione diversa.

```csharp
var started = Now();
var found = UO.WaitJournalLine(started, "success|failed", 3000);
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

<a name="uo-waitjournalline-2-breve-controllo-dallinizio-dellesecuzione---funzione-script"></a>
#### 2. Breve controllo dall'inizio dell'esecuzione - funzione script

**Parametri e flusso di esecuzione:**

- 0 - avvio del runtime, non disabilitazione del timeout. 100 - timeout.
- La riga trovata potrebbe già essere nel registro prima della chiamata.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitJournalLine(0, "notice", 100)))
    {
        var author = UO.LineName();
        UO.Print(author);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitjournalline-3-confine-del-calendario-della-riga-selezionata---classe-di-script"></a>
#### 3. Confine del calendario della riga selezionata - Classe di script

**Parametri e flusso di esecuzione:**

- stamp salva double LineTime senza Convert.ToInt32/Convert.ToString: questa è una data di calendario, non Adesso(). 1500 — millisecondi di attesa.
- Il confine è attivato. La stringa selezionata stessa potrebbe essere adatta se contiene una risposta.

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
        var text = UO.Journal(0);
        if (Truth(UO.LineIndex() >= 0))
        {
            var stamp = UO.LineTime();
            var found = UO.WaitJournalLine(stamp, "response", 1500);
            UO.Print(Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-waitjournalline-execution"></a>
### Esecuzione nel motore

- [`WaitJournalLine`](IT-Runtime-Helpers-A#helper-ac3cd057f080e6dd). Attende il testo nel diario normale o di sistema. `startTime` indica da dove cercare. Il tempo limite si basa sul tempo trascorso. Gli aggiornamenti del diario risvegliano il client. Il controllo alternativo attende al massimo 25 ms e rispetta il tempo rimanente.

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitjournalline-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-waitjournalline-uowaitjournallinestarttime-str-maxwaittimems--uowaitjournallineanyanyany"></a>
#### `UO.WaitJournalLine(startTime, str, maxWaitTimeMS)` — `UO.WaitJournalLine(Any,Any,Any)`

**Parametri:** `startTime` (Any), `str` (Any), `maxWaitTimeMS` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-9#helper-911c15a87399e5ef).
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](IT-Runtime-Helpers-A#helper-ac3cd057f080e6dd): `WaitJournalLine(arguments, false)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "waitjournalline": return WaitJournalLine(arguments, false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitjournallinesystem"></a>
## UO.WaitJournalLineSystem

[Українська](UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [Русский](RU-UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [English](EN-UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [Deutsch](DE-UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [Français](FR-UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [Italiano](IT-UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [Español](ES-UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [繁體中文](ZH-TW-UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [日本語](JA-UO-Topic-journal-Part-2#uo-waitjournallinesystem) · [한국어](KO-UO-Topic-journal-Part-2#uo-waitjournallinesystem)

<a name="uo-waitjournallinesystem-firme-c"></a>
### Firme C#

```csharp
dynamic UO.WaitJournalLineSystem(object? startTime, object? str, object? maxWaitTimeMS);
```

Attende un messaggio opportuno con il nome dell'autore System.

<a name="uo-waitjournallinesystem-parametri"></a>
### Parametri

- `startTime` - Etichetta di inizio richiesta: int Now() in millisecondi, 0 - inizio dell'esecuzione. È accettata anche la data double OLE da LineTime (date moderne 20000…100000 giorni). Gli interi 20000…100000 sono sempre millisecondi, non una data. Non comunicare l'età dell'iscrizione.
- `str` — La sottostringa cercata o diverse alternative tramite |, ad esempio successo|non riuscita. Gli spazi ai bordi di ciascuna alternativa vengono rimossi, le alternative vuote vengono saltate. Questo è testo semplice, non un'espressione regolare. Utilizza un modello non vuoto. Ricerca senza distinzione tra maiuscole e minuscole.
- `maxWaitTimeMS` - Timeout int obbligatorio in millisecondi; un valore positivo limita l'attesa, 0 significa attesa senza limite. I valori negativi sono limitati a 0. L'arresto dello script interrompe l'attesa.

<a name="uo-waitjournallinesystem-valore-restituito"></a>
### Valore restituito

bool - true se viene trovato il testo, false se c'è un timeout positivo senza corrispondenza. Questo non è un indice o una quantità. I valori booleani possono anche essere visualizzati come 1/0 nello script.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-waitjournallinesystem-comportamento"></a>
### Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salva il testo e i campi di una singola voce nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Attende il testo nel diario normale o di sistema. `startTime` indica da dove cercare. Il tempo limite si basa sul tempo trascorso. Gli aggiornamenti del diario risvegliano il client. Il controllo alternativo attende al massimo 25 ms e rispetta il tempo rimanente.
- In questo adattamento, System è identificato dal nome dell'autore, senza distinzione tra maiuscole e minuscole; Il team collabora con la rivista generale ClassicUO.

<a name="uo-waitjournallinesystem-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-waitjournallinesystem-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.WaitJournalLineSystem(Now(), "success|failed", 3000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-waitjournallinesystem-1-in-attesa-dopo-unetichetta-salvata---script-diretto"></a>
#### 1. In attesa dopo un'etichetta salvata - script diretto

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

<a name="uo-waitjournallinesystem-2-breve-controllo-dallinizio-dellesecuzione---funzione-script"></a>
#### 2. Breve controllo dall'inizio dell'esecuzione - funzione script

**Parametri e flusso di esecuzione:**

- 0 - avvio del runtime, non disabilitazione del timeout. 100 - timeout.
- La riga trovata potrebbe già essere nel registro prima della chiamata.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-waitjournallinesystem-3-confine-del-calendario-della-riga-selezionata---classe-di-script"></a>
#### 3. Confine del calendario della riga selezionata - Classe di script

**Parametri e flusso di esecuzione:**

- stamp salva double LineTime senza Convert.ToInt32/Convert.ToString: questa è una data di calendario, non Adesso(). 1500 — millisecondi di attesa.
- Il confine è attivato. La stringa selezionata stessa potrebbe essere adatta se contiene una risposta.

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

<a name="uo-waitjournallinesystem-execution"></a>
### Esecuzione nel motore

- [`WaitJournalLine`](IT-Runtime-Helpers-A#helper-ac3cd057f080e6dd). Attende il testo nel diario normale o di sistema. `startTime` indica da dove cercare. Il tempo limite si basa sul tempo trascorso. Gli aggiornamenti del diario risvegliano il client. Il controllo alternativo attende al massimo 25 ms e rispetta il tempo rimanente.

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitjournallinesystem-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-waitjournallinesystem-uowaitjournallinesystemstarttime-str-maxwaittimems--uowaitjournallinesystemanyanyany"></a>
#### `UO.WaitJournalLineSystem(startTime, str, maxWaitTimeMS)` — `UO.WaitJournalLineSystem(Any,Any,Any)`

**Parametri:** `startTime` (Any), `str` (Any), `maxWaitTimeMS` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#helper-e4dd831d14b438d2).
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](IT-Runtime-Helpers-A#helper-ac3cd057f080e6dd): `WaitJournalLine(arguments, true)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "waitjournallinesystem": return WaitJournalLine(arguments, true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-waitingforjournaltext"></a>
## UO.WaitingForJournalText

[Українська](UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [Русский](RU-UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [English](EN-UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [Deutsch](DE-UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [Français](FR-UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [Italiano](IT-UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [Español](ES-UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [繁體中文](ZH-TW-UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [日本語](JA-UO-Topic-journal-Part-2#uo-waitingforjournaltext) · [한국어](KO-UO-Topic-journal-Part-2#uo-waitingforjournaltext)

<a name="uo-waitingforjournaltext-firme-c"></a>
### Firme C#

```csharp
void UO.WaitingForJournalText(object? startTime, object? maxDelay, object? text);
void UO.WaitingForJournalText(object? startTime, object? maxDelay, object? text, object? equals);
void UO.WaitingForJournalText(object? startTime, object? maxDelay, object? text, object? equals, object? ignoreCase);
void UO.WaitingForJournalText(object? startTime, object? maxDelay, object? text, object? equals, object? ignoreCase, object? skillNameOrObjectId);
```

È previsto testo con modalità di confronto aggiuntive e lancio di abilità/oggetti opzionali.

<a name="uo-waitingforjournaltext-parametri"></a>
### Parametri

- `startTime` — Etichetta obbligatoria Now(), int millisecondi dall'inizio del runtime. Vengono controllate le righe con etichetta non inferiore a startTime; 0 include voci con etichetta zero.
- `maxDelay` - Attesa massima obbligatoria in millisecondi. 0 e valori negativi indicano un passaggio immediato anziché un'attesa infinita.
- `text` — La sottostringa cercata o diverse alternative tramite |, ad esempio successo|non riuscita. Gli spazi ai bordi di ciascuna alternativa vengono rimossi, le alternative vuote vengono saltate. Questo è testo semplice, non un'espressione regolare. Utilizza un modello non vuoto.
- `equals` - Opzionale int: 0 (predefinito) - sottostringa; valore diverso da zero: tutto il testo deve corrispondere a un'alternativa.
- `ignoreCase` - Opzionale int: 0 (predefinito) - con distinzione tra maiuscole e minuscole; diverso da zero: ignora.
- `skillNameOrObjectId` - Abilità opzionale per nome, serial/stringa esadecimale o alias oggetto risolvibile. Prima viene riconosciuto il nome dell'abilità, altrimenti viene utilizzato l'oggetto. 0/linea vuota disabilita l'azione. L'abilità/oggetto viene attivato una volta prima della ricerca.

<a name="uo-waitingforjournaltext-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito, non assegnare la chiamata a una variabile. Una volta completato, GetFoundedTextIndex >= 0 significa che la voce selezionata è ancora disponibile; -1 - non trovato/record eliminato. GetFoundedTextID mostra l'alternativa corrispondente solo se la selezione ha successo.

<a name="uo-waitingforjournaltext-comportamento"></a>
### Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salva il testo e i campi di una singola voce nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- Interrogazione con pausa fino a 25 ms; l'interruzione dello script lo interrompe. Un elenco vuoto di alternative non trova il testo. Per il risultato bool, utilizzare WaitJournalLine con i propri parametri e il significato di un timeout pari a zero.

<a name="uo-waitingforjournaltext-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-waitingforjournaltext-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.WaitingForJournalText");
UO.WaitingForJournalText(Now(), 2000, "notice");
```

<a name="uo-waitingforjournaltext-1-è-prevista-una-sottostringa-script-diretto"></a>
#### 1. È prevista una sottostringa: script diretto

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

<a name="uo-waitingforjournaltext-2-corrispondenza-esatta-senza-maiuscole-e-minuscole---funzione-script"></a>
#### 2. Corrispondenza esatta senza maiuscole e minuscole - funzione script

**Parametri e flusso di esecuzione:**

- startTime=0; maxDelay=0 - un passaggio. è uguale a = 1 — tutto il testo, ignoreCase=1 — nessun caso.
- Viene visualizzato il numero alternativo 0 o 1; una lunga riga con parole aggiuntive non funzionerà.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-waitingforjournaltext-3-esegui-labilità-e-aspettati-il-risultato-classe-di-script"></a>
#### 3. Esegui l'abilità e aspettati il ​​risultato: classe di script

**Parametri e flusso di esecuzione:**

- Il sesto argomento di Nascondersi esegue l'abilità una volta. equals=0 — sottostringa, ignoreCase=1 — nessun caso.
- Le parole nascosto/fallito sono esempi, sostituiscile con il testo del tuo server. Invece di una competenza, puoi specificare serial o lastobject per utilizzare l'oggetto.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-waitingforjournaltext-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-waitingforjournaltext-uowaitingforjournaltextstarttime-maxdelay-text--uowaitingforjournaltextintegerintegerstring"></a>
#### `UO.WaitingForJournalText(startTime, maxDelay, text)` — `UO.WaitingForJournalText(Integer,Integer,String)`

**Parametri:** `startTime` (Integer), `maxDelay` (Integer), `text` (String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](IT-Runtime-Helpers-6#helper-60c509d6f676290f).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](IT-Runtime-Helpers-A#helper-a2530ebebb1f3490): `WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text)

            => WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero);
```

<a name="uo-waitingforjournaltext-uowaitingforjournaltextstarttime-maxdelay-text-equals--uowaitingforjournaltextintegerintegerstringinteger"></a>
#### `UO.WaitingForJournalText(startTime, maxDelay, text, equals)` — `UO.WaitingForJournalText(Integer,Integer,String,Integer)`

**Parametri:** `startTime` (Integer), `maxDelay` (Integer), `text` (String), `equals` (Integer)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](IT-Runtime-Helpers-7#helper-7079f0ee6b874760).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](IT-Runtime-Helpers-A#helper-a2530ebebb1f3490): `WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)

            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```

<a name="uo-waitingforjournaltext-uowaitingforjournaltextstarttime-maxdelay-text-equals-ignorecase--uowaitingforjournaltextintegerintegerstringintegerinteger"></a>
#### `UO.WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase)` — `UO.WaitingForJournalText(Integer,Integer,String,Integer,Integer)`

**Parametri:** `startTime` (Integer), `maxDelay` (Integer), `text` (String), `equals` (Integer), `ignoreCase` (Integer)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](IT-Runtime-Helpers-C#helper-ce2381fc2620aeb5).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](IT-Runtime-Helpers-A#helper-a2530ebebb1f3490): `WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)

            => WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero);
```

<a name="uo-waitingforjournaltext-uowaitingforjournaltextstarttime-maxdelay-text-equals-ignorecase-skillnameorobjectid--uowaitingforjournaltextintegerintegerstringintegerintegerany"></a>
#### `UO.WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, skillNameOrObjectId)` — `UO.WaitingForJournalText(Integer,Integer,String,Integer,Integer,Any)`

**Parametri:** `startTime` (Integer), `maxDelay` (Integer), `text` (String), `equals` (Integer), `ignoreCase` (Integer), `skillNameOrObjectId` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](IT-Runtime-Helpers-A#helper-a2530ebebb1f3490).
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](IT-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(null)`.
- [`InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`](IT-Runtime-Helpers-4#helper-4b34b4cd7f79f627): `TriggerWaitAction(skillNameOrObjectId)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](IT-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadJournalSnapshot`](IT-Runtime-Helpers-F#helper-f57873b3e2886c31): `ReadJournalSnapshot(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`](IT-Runtime-Helpers-D#helper-dc5c2005cb4a8ac5): `JournalEntryTime(entry.Timestamp)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindJournalPatternId`](IT-Runtime-Helpers-F#helper-f79bf12bbaa43b6e): `FindJournalPatternId(journalText, pattern, exactMatch, caseInsensitive)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](IT-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(Math.Min(25, Math.Max(1, timeout)))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase, InjectionValue skillNameOrObjectId)

        {

            int timeout = Math.Max(0, maxDelay);

            bool exactMatch = equals != 0;

            bool caseInsensitive = ignoreCase != 0;

            string pattern = text ?? string.Empty;

            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);

            SelectJournalEntry(null);



            TriggerWaitAction(skillNameOrObjectId);



            do

            {

                int journalCount = Math.Max(0, bridge.JournalEntryCount());

                for (int index = 0; index < journalCount; index++)

                {

                    JournalEntrySnapshot entry = ReadJournalSnapshot(index);

                    int lineTime = entry == null ? -1 : JournalEntryTime(entry.Timestamp);

                    if (lineTime < 0 || lineTime < startTime)

                        continue;



                    string journalText = entry.Text;

                    int matchId = FindJournalPatternId(journalText, pattern, exactMatch, caseInsensitive);

                    if (matchId >= 0)

                    {

                        SelectJournalEntry(entry);

                        foundedTextId = matchId;

                        return;

                    }

                }

                if (timeSource.Now >= deadline)

                    break;

                bridge.Wait(Math.Min(25, Math.Max(1, timeout)));

            }

            while (true);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
