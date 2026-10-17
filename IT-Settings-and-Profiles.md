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

## Gruppi di script salvati

I file salvati rimangono visibili nell’elenco principale di Manager prima della connessione e dopo il riavvio. L’etichetta del gruppo salvato indica che il file è memorizzato ma non caricato nella sessione corrente; non è uno stato di esecuzione. I file caricati mostrano il loro stato reale senza righe duplicate.

Dopo la connessione, il pulsante di caricamento aggiunge il gruppo salvato alla sessione corrente senza eseguirne automaticamente le procedure. L’ordine dei file e le opzioni di avvio automatico vengono conservati. L’avvio automatico si applica a un nuovo accesso, non alla semplice apertura o al riavvio di Manager.

Scaricare un file dalla sessione non lo elimina dal gruppo salvato. Per escluderlo dai caricamenti futuri, rimuovilo nell’editor del gruppo e salva la modifica.
