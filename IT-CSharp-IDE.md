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

Pausa e arresto interagiscono con punti di esecuzione controllati. Una chiamata di blocco arbitraria a una libreria di terze parti richiede il supporto di annullamento nativo. L'inserimento e l'uscita da metodi arbitrari di terze parti, l'osservazione di eventuali variabili locali e la valutazione di espressioni arbitrarie richiedono un debugger CLR separato; queste possibilità non sono implementate qui. Riga per riga `Step` non deve essere considerato completo `StepInto`/`StepOut`.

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
