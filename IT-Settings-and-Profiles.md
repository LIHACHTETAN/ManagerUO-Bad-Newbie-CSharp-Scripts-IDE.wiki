[Українська](Settings-and-Profiles) · [Русский](RU-Settings-and-Profiles) · [English](EN-Settings-and-Profiles) · [Deutsch](DE-Settings-and-Profiles) · [Français](FR-Settings-and-Profiles) · [Italiano](IT-Settings-and-Profiles) · [Español](ES-Settings-and-Profiles) · [繁體中文](ZH-TW-Settings-and-Profiles) · [日本語](JA-Settings-and-Profiles) · [한국어](KO-Settings-and-Profiles)

# Impostazioni e profili


## Zona di salvataggio

Alcuni parametri sono globali per l'installazione e altri sono memorizzati nel profilo del personaggio.

### Profilo del personaggio

- file AutoLoad selezionato;
- firme locali di oggetti;
- la maggior parte delle impostazioni dell'interfaccia di gioco;
- layout e parametri di un carattere specifico.

### Impostazioni globali

- limite FPS e relativi parametri generali di installazione;
- impostazioni da salvare quando si cambia profilo.

## Fare domanda a

Nelle pagine delle impostazioni, **Applica** dovrebbe:

1. leggere lo stato attuale dei campi e delle caselle di controllo;
2. applicare le impostazioni al client attivo;
3. annotarli nell'apposita area del profilo;
4. non reimpostare le caselle di controllo quando si apre nuovamente la pagina.

## Correzioni importanti

- I flag sperimentali vengono salvati dopo l'applicazione;
- FPS non ritorna spontaneamente a 60 dopo il riavvio;
- disabilitando lo spostamento automatico del clic si interrompe una continuazione già pianificata;
- disabilitando i tasti di scelta rapida standard UO non si eliminano le assegnazioni personalizzate;
- Auto Open Doors utilizza una porta serial specifica e limita le richieste ripetute.

## Backup

Prima dell'aggiornamento, copia la directory delle impostazioni e i tuoi script. Non pubblicare il tuo profilo senza averlo cancellato: potrebbe contenere nome del personaggio, indirizzo del server, percorsi e macro personalizzate.

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [API](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes)

<!-- MANAGER-PORTABLE -->
<a name="manager-data"></a>
## Manager: eliminazione e dati locali

Selezionare una scheda e scegliere Elimina profilo, oppure selezionare un gruppo e scegliere Elimina. La conferma mostra il nome. Eliminando un gruppo si eliminano anche i suoi profili; i file degli script restano sul disco.

Arrestare prima le sessioni attive. Manager impedisce di eliminare un profilo o gruppo con sessioni in esecuzione. Annullare conserva i dati.

La cartella Game Manager accanto a Manager contiene profili, impostazioni, layout, dati WebView2 e nuove credenziali. Credentials conserva password cifrate con Windows DPAPI. Un altro utente Windows o computer richiede di reinserirle. Le vecchie voci Windows Credential Manager restano leggibili finché non vengono sostituite.

[Modalità dei comandi e IDE offline](IT-Command-Modes-and-Offline-IDE)

## FPS e immagini senza scie

La finestra di gioco aperta tramite Manager usa il limite FPS scelto senza una pausa aggiuntiva dopo ogni fotogramma. Imposta gli FPS nelle opzioni del client e premi Apply. La riduzione degli FPS nella finestra inattiva è un’opzione separata. Il numero scelto è un limite massimo; le prestazioni reali dipendono dalla scena, dal computer e dal driver grafico.

I buffer colore, profondità e stencil del mondo vengono cancellati prima di ogni fotogramma. Questo evita che vecchie ombre e scie rimangano nelle aree scoperte dopo un movimento della telecamera. Chiudere la finestra di gioco mantiene la sessione e gli script in esecuzione.

## Script offline e insieme di avvio salvato

Manager conserva l’elenco di ogni profilo in `Game Manager/ScriptWorkspaces`, anche se è vuoto. Il caricamento aggiunge il file all’elenco. Avvia esegue lo script preparato. [Lavorare con una sessione di Manager](IT-Session-Workflow)

Salva insieme conserva esplicitamente lista, ordine e opzioni di avvio per il prossimo accesso. Caricare o scaricare da solo non modifica l’insieme salvato né elimina il file. Salvare codice non riavvia uno script attivo; il prossimo avvio o Reload legge il file salvato.

## Gruppi e sessione condivisa

Seleziona un gruppo per connettere o disconnettere i profili con i pulsanti corrispondenti. Un profilo attivo non riceve una seconda sessione. Disconnetti termina le sessioni del gruppo; chiudere solo la finestra di gioco mantiene sessione e script. Manager apre la stessa IDE e API Manual anche per Client senza IDE integrata. Le sezioni possono essere separate, ridimensionate e ripristinate.

## Mappa, distanza e limite di movimento

La mappa prepara l’immagine completa della mappa del mondo corrente e mostra l’avanzamento. La lettura iniziale richiede tempo; poi la cache permette di spostare la vista senza ricaricare ogni zona. La rotella ingrandisce attorno al puntatore. Distanza dalla destinazione e limite sono nella finestra della mappa; i pulsanti delle abilità sono rimossi.

`UO.LimitMove(2000)` limita la distanza tra partenza e destinazione secondo `max(abs(targetX-startX), abs(targetY-startY))`. Il percorso può essere più lungo. `UO.LimitMove(0)` elimina questo limite. In uno script la chiamata imposta il limite per gli spostamenti verso coordinate, `Follow` e le richieste di percorso nell’esecuzione corrente. Entrambe le mappe usano il limite salvato della sessione, modificabile con un comando autonomo nella chat. Restano validi i limiti e i timeout specificati per ogni chiamata. [UO.LimitMove](IT-API-UO-LimitMove)

## Ping e messaggi di errore

Ping indica il metodo: risposta del gioco, ICMP o TCP. Confronta valori dello stesso metodo. Una connessione diretta di Manager non è classificata come proxy; i veri percorsi proxy non vengono aggirati. Manager non può eliminare la latenza di rete o server. Gli errori indicano causa e possibile rimedio nella lingua scelta; la diagnostica tecnica del compilatore resta disponibile.
<!-- MANAGER-COPY-CONTROLS -->

## Copiare profili e gruppi

Il pulsante + accanto a Gruppi crea un gruppo. Il menu ⋯ aggiunge profili, connette o disconnette tutto il gruppo selezionato e consente di rinominarlo, copiarlo o eliminarlo. Il menu ⋯ della scheda del personaggio copia o elimina il profilo.

La copia conserva connessione, proxy, moduli e il set di script salvato: percorsi, ordine e avvio automatico. La copia di un gruppo include tutti i suoi profili. Nuovi identificatori e password salvate sono indipendenti; una porta locale fissa passa alla scelta automatica. Le copie restano disconnesse. I file di codice vengono condivisi tramite i percorsi salvati, senza duplicarli. Eliminare una copia conserva l’originale e i file degli script.
<!-- MANAGER-SEVEN-SETTINGS -->

## Impostazioni del gestore

Lingua dell’interfaccia · Tema · Client · Servizio locale · Editor · Script · Scorciatoie da tastiera · Backup · Pannelli · Aggiornamenti

Le impostazioni di connessione e del client vengono salvate separatamente per ogni profilo.

Gli stessi C# IDE e API Manual del client grafico. Le finestre condividono una sessione; editor e manuale sono disponibili anche offline.

File, ordine e avvio automatico del profilo selezionato.

Le scorciatoie del manager funzionano fuori dai campi di testo e dalle finestre di dialogo aperte. Quelle dell’editor si configurano in C# IDE.

| Scorciatoie da tastiera | Moduli |
| --- | --- |
| `Ctrl + Shift + M` | Mappa |
| `Ctrl + Shift + I` | C# IDE |
| `Ctrl + Shift + A` | API Manual |
| `Ctrl + Shift + J` | Registro unificato |
| `Ctrl + Shift + P` | Impostazioni del profilo |
| `Ctrl + Shift + O` | Impostazioni del gestore |

### Backup

Per il backup, chiudi il manager e tutte le sessioni di gioco, quindi copia l’intera cartella Game Manager. Per ripristinare, chiudi i programmi e ricopia il contenuto del backup in questa cartella.

Le password salvate sono crittografate e ripristinabili solo con lo stesso account Windows. Chiavi API e impostazioni delle IA esterne sono conservate separatamente.

Prima del primo backup, salva nuovamente le password nel nuovo manager. Copia separatamente i file del gioco e gli script esterni alla cartella delle impostazioni.
<!-- EXECUTION-OWNERSHIP -->

## Stato di esecuzione e impostazioni di gioco

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

La casella grafica C# IDE controlla l’editor, non l’esecuzione del motore. L’autorizzazione esplicita del modulo di sessione in Manager è un controllo separato.

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings)

<!-- MANAGER-WORKFLOW-REV10 -->

## Aggiornamenti di ManagerUO

In « Impostazioni del gestore → Aggiornamenti », attivare il controllo all’avvio. Attivare anche l’installazione automatica per scaricare e installare gli aggiornamenti disponibili. Il controllo immediato avvia una verifica manuale. L’installazione è disponibile quando esiste un pacchetto verificabile. ManagerUO confronta versione, revisione e data di pubblicazione su GitHub.

Salvare i profili modificati prima dell’installazione. ManagerUO mostra l’avanzamento del download e della verifica, chiude le sessioni attive e passa l’installazione a un processo separato. Al termine ManagerUO si riavvia con profili e impostazioni salvati. Quando manca un pacchetto adatto all’aggiornamento automatico, ManagerUO mostra la versione disponibile.

## Avvio autonomo del client grafico

Aprire `ClassicUO.exe` senza ManagerUO. Nella schermata di accesso scegliere un profilo ManagerUO da un gruppo o scegliere l’accesso manuale e inserire account e password. Il cambio di profilo può riavviare il client per caricare versione e file di gioco. Se disponibile, il client legge la password salvata dall’archivio protetto dell’utente Windows in uso.

L’ultimo profilo aperto in una finestra di gioco da ManagerUO trasmette indirizzo e porta effettivi del server, versione del client, cartella dei file di gioco, crittografia e opzioni di riconnessione a `settings.json`. La finestra gestita usa il gateway locale della sessione. L’avvio autonomo usa i parametri del server di gioco. Le password dei profili rimangono nell’archivio protetto di ManagerUO.

[Sessioni di ManagerUO](IT-Session-Workflow)
