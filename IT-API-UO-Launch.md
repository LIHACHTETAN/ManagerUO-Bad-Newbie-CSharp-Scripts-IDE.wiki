[Українська](API-UO-Launch) · [Русский](RU-API-UO-Launch) · [English](EN-API-UO-Launch) · [Deutsch](DE-API-UO-Launch) · [Français](FR-API-UO-Launch) · [Italiano](IT-API-UO-Launch) · [Español](ES-API-UO-Launch) · [繁體中文](ZH-TW-API-UO-Launch) · [日本語](JA-API-UO-Launch) · [한국어](KO-API-UO-Launch)

# UO.Launch

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.Launch(object? arg0);
int UO.Launch(object? arg0, object? arg1);
int UO.Launch(object? arg0, object? arg1, object? arg2);
int UO.Launch(object? arg0, object? arg1, object? arg2, object? arg3);
```

## Parametri

- `file` — Percorso/nome obbligatorio del programma o documento; convertito in testo, gli spazi esterni vengono rimossi. Un valore vuoto fornisce 0 e un messaggio di errore. Per selezionare il programma esatto utilizzare il percorso completo; Non è necessario aggiungere virgolette esterne al file stesso.
- `workingDirectory` - Cartella di lavoro opzionale del processo. Se c'è un'omissione o una riga vuota, viene occupata la cartella dello script corrente. Se il runtime non dispone di tale cartella, bridge utilizza la cartella di lavoro corrente del client. Questa non è sempre la cartella del gioco o la cartella del client EXE.
- `hidden` — Valore booleano opzionale, predefinito false. true disabilita l'apertura tramite la shell del sistema operativo e richiede l'avvio senza una finestra della console; hai bisogno di un file eseguibile. false consente le associazioni di documenti. Il programma GUI stesso può ancora mostrare la sua finestra.

## Valore restituito

int: 1 (true) se Process.Start ha restituito un oggetto processo; altrimenti 0 (false). In C# controlla risultato == 1 o risultato != 0; int non può essere direttamente paragonato a true. Questo non è PID, un codice di uscita o una conferma del completamento dei lavori. Se si verifica un'eccezione, viene emesso un errore e viene restituito 0. Quando si apre un documento tramite un programma già in esecuzione, il sistema operativo a volte non restituisce un nuovo processo: 0 in questo caso non dimostra che il documento non è stato aperto.

## Comportamento

- Sono consentiti solo sovraccarichi da uno a quattro argomenti, nell'ordine specificato. Per specificare nascosto e lasciare la cartella di lavoro predefinita, passare una stringa vuota come terzo argomento. Le conversioni di file/parametri/workingDirectory in testo non verificano in anticipo l'esistenza del file.
- La cartella predefinita è determinata dallo script attualmente in esecuzione. Con hidden=true il percorso relativo del programma viene prima controllato rispetto a workingDirectory. La ricerca parziale e le associazioni del nome del sistema operativo sono specifiche del sistema; il percorso completo elimina l'ambiguità. Se la cartella o il programma di lavoro non è disponibile, l'avvio potrebbe non riuscire.
- Il processo esterno viene eseguito in modo indipendente. Launch non attende il completamento, non legge stdout/stderr e non lo termina quando lo script viene interrotto. true per nascosto è una richiesta di un metodo di lancio e non una garanzia dell'invisibilità di eventuali finestre. L'oggetto Process viene rilasciato dopo la richiesta; il programma in esecuzione continua a funzionare.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Apri un rapporto di mining già pronto: script diretto

**Parametri e flusso di esecuzione:**

- Posiziona il loot-report.txt esistente accanto allo script. Il sistema operativo lo apre con l'applicazione assegnata al file .txt. Main restituisce il risultato della richiesta Launch, non il contenuto del report e non la conferma della sua lettura.

```csharp
var started = UO.Launch("loot-report.txt");
return started;
```

### 2. Passa il percorso con spazi all'editor - funzione dello script

**Parametri e flusso di esecuzione:**

- La cartella e il report devono esistere; sostituiscili con i tuoi. Chr(34) racchiude il percorso completo del report tra virgolette doppie all'interno degli argomenti. notepad.exe deve essere accessibile al sistema. false abilita la normale finestra dell'editor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var report = "C:\\UO Scripts\\loot report.txt";
    var arguments = Chr(34) + report + Chr(34);
    return UO.Launch("notepad.exe", arguments, "C:\\UO Scripts", false);
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

### 3. Preparare un elenco di registri locali senza una finestra della console: classe di script

**Parametri e flusso di esecuzione:**

- L'esempio di Windows esegue il cmd.exe integrato. Nella cartella dello script viene creato o sovrascritto log-files.txt con un elenco di *.logs. Un terzo argomento vuoto salva la cartella dello script, true nasconde la console. true da Main significa solo avvio: il file potrebbe non essere ancora pronto, e l'assenza di *.log o un errore dell'utilità non modifica il risultato già ottenuto Launch.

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
        var started = UO.Launch("cmd.exe", "/d /c dir /b *.log > log-files.txt", "", true);
        if (Truth(started == 0))
        {
            return false;
        }

        return true;
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
