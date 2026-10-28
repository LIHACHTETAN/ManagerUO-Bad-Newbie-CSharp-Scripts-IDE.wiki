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
