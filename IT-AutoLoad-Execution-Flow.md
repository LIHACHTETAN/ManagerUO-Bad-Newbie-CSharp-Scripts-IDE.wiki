# Avvio di AutoLoad e degli script C# normali

Manager e Full Client eseguono gli script C# nella sessione del personaggio corrispondente. Questi metodi interni gestiscono la selezione AutoLoad, la preparazione del file e l’esecuzione dei comandi. L’accettazione consente di iniziare. Il risultato arriva al termine dell’elaborazione.

| Metodo interno | Scopo | Input | Risultato | Chiamate |
| --- | --- | --- | --- | --- |
| `CaptureAutoloadControls` | Raccoglie lo stato dei controlli AutoLoad. | Profilo del personaggio e azione AutoLoad corrente. | Elenco file, percorso scelto, stato, messaggio e numero dell’azione. | `GetAutoloadFileNames`, `SelectKnownAutoloadFileName` |
| `TrySetSelectedAutoloadFile` | Sceglie un file AutoLoad esistente e salva la modifica al profilo. | Nome del file e permesso di usare la scelta predefinita. | Vero per un file accettato, compreso quello già selezionato. | `OnSelectedAutoloadSelectionChanged`, `ProfileManager.SaveCurrentProfile` |
| `RequestSelectedAutoloadAction` | Richiede il caricamento, ricaricamento o scaricamento. | Azione, indicatore di avvio e callback finale facoltativo. | Accettazione della richiesta. Il callback riceve esito e messaggio. | `RequestIdeFileRemoval`, `ReadSelectedAutoloadForAction` |
| `ReadSavedLaunchSourceAsync` | Legge il codice salvato o riutilizza il testo di una versione verificata. | Percorso completo e token di annullamento. | Testo sorgente e indicatore di versione se il file system lo supporta. | `FileContentHash.CaptureStamp` |
| `GetLaunchProcedures` | Trova le procedure, verifica le dipendenze e prepara l’avvio. | Codice, percorsi, dati di sessione e nome facoltativo della procedura. | Procedure trovate e, se possibile, dati di avvio riutilizzabili. | `CSharpLaunchCatalogue.DependenciesAreCurrent`, `CSharpScriptEngine.PrepareSubmissionLaunchAsync`, `DiscoverProcedures` |
| `ReloadFileCore` | Aggiorna le procedure di uno script normale dopo lettura o modifica. | Percorso, testo facoltativo dell’editor e numero della richiesta. | Procedure aggiornate o errore di lettura. | `ReadSavedLaunchSourceAsync`, `GetLaunchProcedures`, `QueueLaunchPreparation` |
| `RunChatCommandCore` | Analizza il comando di chat. `UO.Method(...)` evita la ricerca nel file AutoLoad selezionato. | Comando e richiesta di avvio facoltativa. | Indica se il comando è stato accettato o gestito. | `ParseChatCommand`, `ExecuteInlineScriptCommand`, `QueueSelectedAutoloadCommand` |
| `BeginSelectedAutoloadPreparation` | Collega la preparazione alla selezione AutoLoad attuale. | Numero dell’azione, token di sessione e token padre facoltativo. | Origine di annullamento collegata ai token ricevuti. | `CancellationTokenSource.CreateLinkedTokenSource` |

Il file salvato viene riletto se cambiano identità o data di modifica. Le dipendenze si verificano separatamente. Un nuovo AutoLoad annulla una preparazione superata. Lo script in esecuzione conserva il proprio codice. Scaricare o ricaricare esplicitamente AutoLoad arresta le procedure del file selezionato.

[Regole di avvio di AutoLoad](IT-AutoLoad-and-Macros#autoload-launch-rules) · [Esecuzione dei comandi del motore](IT-Runtime-Call-Flow)
