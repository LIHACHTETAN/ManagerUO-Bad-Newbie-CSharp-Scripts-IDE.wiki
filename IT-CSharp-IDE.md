[Українська](CSharp-IDE) · [Русский](RU-CSharp-IDE) · [English](EN-CSharp-IDE) · [Deutsch](DE-CSharp-IDE) · [Français](FR-CSharp-IDE) · [Italiano](IT-CSharp-IDE) · [Español](ES-CSharp-IDE) · [繁體中文](ZH-TW-CSharp-IDE) · [日本語](JA-CSharp-IDE) · [한국어](KO-CSharp-IDE)

# C# Scripts IDE

L'editor Monaco viene eseguito nella shell Eclipse Theia. Roslyn fornisce controllo della compilazione, suggerimenti per la sostituzione dello snippet corrente, informazioni sul tipo al passaggio del mouse, passaggio alla definizione, struttura del file e firme di sovraccarico.

## Crea, apri e salva

| Formato | Come usare |
| --- | --- |
| `.csx` | C#-scenario della sessione di gioco corrente. Sono disponibili `UO`, `Args`, `Cancellation`, `WaitAsync` e `Checkpoint`. |
| `.cs` | Un tipico programma C# completo con spazi dei nomi e classi: `ICSharpScript`, `Main` o operatori di livello superiore. |
| `.csproj` | Progetto SDK con `NuGet`, `ProjectReference` e build/run normale. |
| `.sln`, `.slnx` | File di testo dell'area di lavoro: apertura e salvataggio. Non sono script autonomi da eseguire. |
| `.dll` | Un assembly gestito con punto di ingresso dello script può essere eseguito come artefatto. Una libreria senza ingresso si collega tramite Reference/HintPath o #r. Dopo Compile trasferisci anche .dll.csharp.json e le dipendenze. |
| `.cse` | Script protetto: Run funziona senza password; protezione e recupero del sorgente tramite Decrypt richiedono una password. |
| Altri formati di testo | Crea, apri e salva con l'estensione originale, senza essere costretto a rinominarlo in `.csx`. |
| Formati binari | Visualizzazione disponibile o applicazione associata. Non decodificare o memorizzare dati binari come testo C#. |

## Lavorare con la sceneggiatura

- Crea un file del formato selezionato o aprine uno esistente.
- `Validate` mostra errori di compilazione.
- `Run` esegue uno script o un progetto supportato nella sessione corrente.
- `Pause`/`Resume` controlla l'esecuzione corrente; `Stop` richiede la cancellazione.
- I tooltip dopo `UO.` mostrano i metodi di gioco, dopo la variabile - i membri del suo tipo C#. Al passaggio del mouse sono visibili le informazioni sul tipo e sulla firma; Andando alla definizione si apre la posizione del codice corrispondente.

## Debug per righe di codice sorgente

Per `.csx` e normale `.cs`, ferma alla prima riga eseguibile, file e riga correnti, punti di interruzione, `Pause`/`Continue`, vai alla riga successiva (`Step`) e annulla (`Stop`) sono disponibili.

Pausa e arresto agiscono nei punti di controllo del codice sorgente. Una chiamata bloccante a una libreria esterna richiede il proprio supporto per l’annullamento. `Step` passa alla successiva riga sorgente strumentata; `StepInto`/`StepOut` arbitrari richiedono un debugger gestito.

## Istantanee delle variabili dell’esecuzione selezionata

`Locals`, i campi e le costanti del sorgente C# mostrano istantanee registrate dal codice strumentato nei punti di controllo. Selezionare l’esecuzione effettiva e il relativo frame sorgente: i valori appartengono solo a quell’esecuzione, anche quando altri script sono eseguiti in parallelo. L’istantanea rimane stabile durante la pausa; al termine restano gli ultimi valori acquisiti.

L’anteprima usa dati copiati e non richiama getter utente, enumeratori, `ToString` o espressioni arbitrarie. Sono frame sorgente, non l’intero stack CLR. I valori puntatore, `ref`, ref-like e non acquisiti sono indicati come non disponibili. `Watch` legge soltanto un identificatore acquisito nell’ambito C# selezionato; non valuta espressioni come `count + 1` o chiamate di metodi.

Esempio completo `inspection.csx`: avviare Debug e impostare un punto di interruzione su `UO.Print`. Esaminare `count`, `state` e `limit`; in `Watch` inserire un nome acquisito, per esempio `count`.

~~~csharp
const int limit = 3;
int count = 2;
string state = "ready";
UO.Print(state + ": " + count + "/" + limit);
~~~

## Errori del tentativo di avvio corrente

Uno script caricato conserva gli errori dopo la conclusione e la modifica fino al tentativo di avvio successivo. Un nuovo tentativo cancella soltanto gli errori precedenti del file proprietario e mostra quelli del tentativo corrente; un’esecuzione riuscita lascia vuoto il suo elenco. Per un progetto, i messaggi appartengono al `.csproj` avviato anche quando l’errore è in un altro file sorgente. Lo scaricamento cancella gli errori di quel proprietario; quelli degli altri script rimangono. Le risposte tardive di vecchie esecuzioni o verifiche vengono scartate. I documenti mai avviati mantengono la verifica corrente dell’editor.

Il file dell'editor e il set di esecuzione automatica vengono gestiti separatamente. Per eseguire al successivo avvio del profilo manager, salvare lo script supportato nel set di script di questo profilo.

[Struttura del programma](IT-CSharp-Structure) · [Manuale C#](IT-CSharp-Language-Manual) · [Riferimento completo C#](IT-CSharp-Complete-Reference) · [Comandi di gioco](IT-UO-API-by-Topic)

<!-- CSharp-ENTRY-START -->
Nel normale codice `.cs` o `.csproj`, `Main` o le istruzioni di primo livello hanno priorità anche se l’assembly contiene `ICSharpScript`. Senza un punto di ingresso eseguibile, serve una sola classe `ICSharpScript` pubblica e non astratta con un costruttore pubblico senza parametri. L’API di gioco è accessibile tramite il contesto passato o `CSharpScriptContext.Current`, non tramite una variabile globale `UO` non dichiarata.
<!-- CSharp-ENTRY-END -->

<!-- CSHARP-ARTIFACT-GUIDES -->

- [Compilare e decompilare C#](IT-CSharp-Compile-and-Decompile)
- [Script C# protetti e password](IT-CSharp-Protected-Scripts)


<!-- SHARED_CSHARP_SESSION -->

Client e Full_Client includono gli script C# e AutoLoad e condividono una sessione con Manager. Chiudere e riaprire la finestra di gioco conserva la connessione e gli script in esecuzione. Il C# Scripts IDE integrato è disponibile in Full_Client. In Client, gestisci gli script con Manager e Macros; abilita o disabilita C# e AutoLoad in Bad Newbie.


[Info / Hide / Mount / Global](IT-Information-and-Shared-Globals)

[Modalità dei comandi e IDE offline](IT-Command-Modes-and-Offline-IDE)
<!-- MANAGER-NATIVE-API-OBSERVATION -->

In Manager, la scheda Script sotto la tabella dei personaggi apre il debug. Il pannello mostra le chiamate UO native effettive con parametri, risultati ed errori. Seleziona una riga per vedere i parametri. L’osservazione parte aprendo il pannello, senza riavviare lo script. Le operazioni gestite direttamente da C#, incluso UO.Wait, potrebbero non apparire nell’elenco. L’output dello script è disponibile separatamente.

<!-- CSHARP-ENTRY-SELECTION -->
## Main e file selezionato

Scrivi i comandi direttamente nel file .csx. Main identifica l’esecuzione principale nell’elenco. Un file .cs supporta istruzioni di primo livello, static Main o ICSharpScript. Start, Pause e Stop riguardano file ed esecuzione selezionati. Pause e Stop sono disabilitati per un file caricato ma non avviato.


<!-- CSHARP-COMPILER-SAFETY -->
## Il codice C# valido ha priorità

Le regole C# vengono verificate sul codice sorgente originale dell’utente. Gli errori reali del compilatore mantengono file, riga e colonna originali; il codice generato per l’ispezione non deve introdurre errori nel codice valido.

Una costante locale viene acquisita solo dopo la dichiarazione, quando la lettura è consentita nell’ambito corrente. Un valore non disponibile viene omesso e può comparire a un punto di controllo successivo. Le costanti di campo mantengono le normali regole C#.

Se l’ispezione delle variabili è incompatibile con un costrutto, la compilazione viene ripetuta senza leggere i valori. I punti di controllo dell’esecuzione restano attivi quando possono essere inseriti correttamente. L’ultima alternativa usa il C# originale senza trasformazioni generate: in tale modalità non sono disponibili istantanee delle variabili locali o dei campi C# né punti di controllo del sorgente per `Pause`/`Step`. L’archivio condiviso di `UO.SetGlobal`/`UO.GetGlobal` è indipendente dall’ispezione delle variabili locali.

Questo esempio `.csx` completo stampa `5`. Il debugger non legge la costante locale `limit` prima della dichiarazione.

~~~csharp
int CalculateTotal()
{
    int value = 2;
    const int limit = 3;
    return value + limit;
}

UO.Print(CalculateTotal());
~~~


<!-- CSHARP-RUNNING-AND-PROCEDURES -->
## File grandi e ispezione dei valori

`.cs` e `.csproj` restano normale C# completo. Se le istantanee ripetute delle variabili ingrandirebbero troppo il codice generato, viene omessa soltanto la cattura facoltativa dei valori. Questa modalità conserva punti di controllo, interruzioni e Pause/Step/Stop; non limita lunghezza, sintassi o esecuzione. Variabili locali e campi possono non essere disponibili; non vengono riutilizzati valori di un’esecuzione precedente. I valori UO condivisi tramite `UO.SetGlobal`/`UO.GetGlobal` restano disponibili indipendentemente.

## Leggere un errore

Problems, suggerimenti dell’editor e messaggio esteso conservano codice e testo originali dell’errore, file, riga e colonna. Cause, aspettative motivate ed esempi usano la lingua scelta. Un token appare solo con un’istantanea sorgente corrispondente; la riga attuale può essere già diversa da quella verificata. L’esempio illustra una categoria di errore, senza garantire una correzione automatica. Un errore nativo conserva la sua origine: citare `CSxxxx` nel messaggio non lo trasforma in un errore del compilatore.

## Script aperti esplicitamente

Un file in una sottocartella caricato esplicitamente conserva la voce Main eseguibile dopo l’aggiornamento del catalogo. L’indicizzazione dell’area di lavoro non carica né esegue da sola altri documenti. Aggiornare il catalogo non equivale a scaricare un file.

## Due impostazioni indipendenti per le procedure

Queste opzioni API appartengono al contesto di esecuzione dello script. Le tre caselle dell’interfaccia seguono [regole di avvio di AutoLoad](IT-AutoLoad-and-Macros#autoload-launch-rules) separate.

Il gestore controlla le nuove richieste di procedure. true rifiuta l’ammissione mentre un’altra procedura è attiva, in pausa o in arresto; le esecuzioni già presenti non vengono terminate.

Le procedure gestite di un file usano una coda di ammissione annullabile. L’attesa non blocca il thread del gioco. Le normali chiamate dirette di metodi C# restano normali chiamate.

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

La casella grafica C# IDE controlla l’editor, non l’esecuzione del motore. L’autorizzazione esplicita del modulo di sessione in Manager è un controllo separato.

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

~~~csharp
UO.SingleProcedureExecution(false);
UO.SingleProcedurePerFile(true);
{
    using var healing = Callbacks.Register("Healing", async _ => { UO.Print("healing-start"); await WaitAsync(200); UO.Print("healing-end"); });
    using var weapon = Callbacks.Register("Weapon", _ => { UO.Print("weapon"); return System.Threading.Tasks.Task.CompletedTask; });
    UO.Exec("Healing");
    UO.Exec("Weapon");
    while (UO.FunRunning("Healing") != 0 || UO.FunRunning("Weapon") != 0)
        await WaitAsync(10);
}
~~~

## Esempi autonomi del linguaggio C#

I progetti sorgente locali Client e Full_Client contengono 22 programmi autonomi leggibili in `Project_Client/tests/CSharpLanguageSemantics/Scripts` e `Project_Full/tests/CSharpLanguageSemantics/Scripts`. I risultati attesi sono in `language-cases.json`. La matrice ha 88 casi: sorgente o forma compilata serializzata, ciascuna con osservazione attiva e disattiva. Sono esempi concreti, non una verifica di ogni possibile programma o dell’intera API .NET.

<!-- CSHARP-CANCELLATION-CLEANUP -->
## Gestori di annullamento CLR

Le chiamate dirette a CancellationToken.Register e UnsafeRegister mantengono la pulizia per callback a blocco o espressione, gruppi di metodi e variabili delegate. Gli altri flussi ordinari dello script rispettano ancora Stop.

Le registrazioni indirette tramite delegate del registratore, dynamic, reflection, librerie esterne o expression tree non vengono riscritte automaticamente. Applicare esplicitamente ClassicUO.CSharp.CSharpExecutionScope.CancellationCleanup al callback, come nel secondo esempio completo. È un’API di pulizia, non una sintassi separata.

Dopo Stop i comandi di gioco UO restano bloccati. La pulizia CLR può liberare le risorse. CancelAsync non attende la conclusione di un callback async void; la continuazione è lavoro CLR separato.

Registrazione diretta; l’annullamento crea cleanup-direct.log accanto al programma.

~~~csharp
{
    var log = System.IO.Path.Combine(System.AppContext.BaseDirectory, "cleanup-direct.log");
    using var registration = Cancellation.Register(() =>
    {
        System.IO.File.AppendAllText(log, "cleanup" + System.Environment.NewLine);
    });
    while (true)
        await WaitAsync(100);
}
~~~

Wrapper esplicito per una chiamata indiretta al registratore; anche cleanup-indirect.log viene salvato accanto al programma.

~~~csharp
{
    var log = System.IO.Path.Combine(System.AppContext.BaseDirectory, "cleanup-indirect.log");
    System.Action cleanup = () => System.IO.File.AppendAllText(log, "cleanup" + System.Environment.NewLine);
    System.Func<System.Action, System.Threading.CancellationTokenRegistration> register = Cancellation.Register;
    using var registration = register(
        global::ClassicUO.CSharp.CSharpExecutionScope.CancellationCleanup(cleanup)!);
    while (true)
        await WaitAsync(100);
}
~~~
<!-- /CSHARP-CANCELLATION-CLEANUP -->

<!-- /CSHARP-RUNNING-AND-PROCEDURES -->
<!-- EXECUTION-OWNERSHIP -->

## Stato di esecuzione e impostazioni di gioco

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

La casella grafica C# IDE controlla l’editor, non l’esecuzione del motore. L’autorizzazione esplicita del modulo di sessione in Manager è un controllo separato.

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings)

[Sessioni di gioco e riconnessione](IT-Sessions-and-Reconnect) · [Numeri degli errori e risoluzione dei problemi](IT-Errors)
