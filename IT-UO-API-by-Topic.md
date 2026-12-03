[Українська](UO-API-by-Topic) · [Русский](RU-UO-API-by-Topic) · [English](EN-UO-API-by-Topic) · [Deutsch](DE-UO-API-by-Topic) · [Français](FR-UO-API-by-Topic) · [Italiano](IT-UO-API-by-Topic) · [Español](ES-UO-API-by-Topic) · [繁體中文](ZH-TW-UO-API-by-Topic) · [日本語](JA-UO-API-by-Topic) · [한국어](KO-UO-API-by-Topic)

# UO API per argomento

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Scegli un argomento in base a ciò che vuoi fare. La pagina di ogni comando descrive parametri e valore restituito e include esempi.

[Chiamate del motore e funzioni interne](IT-Runtime-Call-Flow)

[Quando usare i comandi UO](IT-API-When-to-Use)

<!-- UO-TOPIC-NAV -->

- [Personaggi, equipaggiamento e creature](#uo-task-character)
- [Oggetti, contenitori e scambi](#uo-task-items)
- [Movimento, mappe e mondo](#uo-task-movement)
- [Bersagli, combattimento e magia](#uo-task-targeting)
- [Comunicazione e diario](#uo-task-journal)
- [Interfaccia e controlli del client](#uo-task-client-ui)
- [Sessioni, profili e script](#uo-task-client-connection)
- [Dati, integrazioni e diagnostica](#uo-task-http)

<a name="uo-task-character"></a>

## Personaggi, equipaggiamento e creature

| Sezione | Destinazione |
| --- | --- |
| [Carattere](IT-UO-Topic-character) | Lo stato del tuo personaggio, caratteristiche, resistenze ed equipaggiamento. Per un'entità specifica, utilizzare un sovraccarico con serial se è sulla scheda comando. [UO.Equipt](IT-UO-Topic-character#uo-equipt-integer). |
| [Personaggi e creature](IT-UO-Topic-mobiles) | Personaggi, NPC, mostri e animali domestici già conosciuti dal cliente. Serial definisce una creatura specifica, body/type la sua grafica; questi sono significati diversi. [UO.IsNPC](IT-UO-Topic-mobiles#uo-isnpc-explicit). |
| [Potenziamenti ed effetti](IT-UO-Topic-buffs-effects) | Pannello di controllo degli effetti e dello stato. Un controllo di stato negativo non significa che tutti i possibili effetti siano assenti. |
| [Abilità](IT-UO-Topic-skills) | Applicazione delle competenze, lettura dei valori e gestione dei blocchi delle competenze. Il nome della competenza e la disponibilità dell'azione dipendono dai dati supportati dal client/server. |

<a name="uo-task-items"></a>

## Oggetti, contenitori e scambi

| Sezione | Destinazione |
| --- | --- |
| [Oggetti](IT-UO-Topic-items) | Proprietà, uso e trasferimento degli oggetti. Serial seleziona un elemento specifico; type/graphic seleziona la vista. Il trasferimento delle unità impilabili e il numero di articoli trasferiti hanno parametri diversi. |
| [Contenitori](IT-UO-Topic-containers) | Leggi il contenuto, apri e seleziona il contenitore di destinazione. Un contenitore chiuso o non ancora caricato non fornisce al cliente un elenco completo degli articoli. |
| [Cerca](IT-UO-Topic-search) | Selezione di un'area di ricerca e filtri, elaborazione del risultato, elenco degli elementi trovati ed eccezioni. Verificare il valore “non trovato” sulla scheda comando: serial, quantità e lista - risultati diversi. |
| [Negozi e venditori](IT-UO-Topic-shops-vendors) | Acquisto, vendita, elenchi di negozi, ritardi e prezzi commerciali personali. AllPrice e MassPriceMove utilizzano type dell'oggetto dove specificato nelle loro opzioni. |
| [Commercio](IT-UO-Topic-trade) | Finestra per lo scambio sicuro tra giocatori: partecipante, contenitore, stato, conferma e annullamento. |

<a name="uo-task-movement"></a>

## Movimento, mappe e mondo

| Sezione | Destinazione |
| --- | --- |
| [Movimento](IT-UO-Topic-movement) | Movimento dei personaggi, costruzione del percorso, porte, ostacoli e ritardi nei passi. I comandi per spostare gli oggetti si trovano in Oggetti → Moving Oggetti. [UO.LimitMove](IT-API-UO-LimitMove) — Limite della distanza di movimento. |
| [Mondo e geometria](IT-UO-Topic-world-geometry) | Coordinate, distanze, linea di vista, capacità di attraversare il paese e dati cartografici. Ottenere un percorso è descritto separatamente in Movimento. |
| [Multi e case](IT-UO-Topic-multis-houses) | Oggetti compositi del mondo: case e altri multi, loro parti e posizione sulla mappa. |
| [Barche](IT-UO-Topic-boats) | Controllare il movimento e l'arresto della barca; La disponibilità della squadra è determinata dalla barca e dal server attuali. |

<a name="uo-task-targeting"></a>

## Bersagli, combattimento e magia

| Sezione | Destinazione |
| --- | --- |
| [Targeting](IT-UO-Topic-targeting) | Risposta manuale con cursore target e risposta preimpostata WaitTarget. L'impostazione di un obiettivo previsto e l'esecuzione di un'azione sono operazioni separate. |
| [Combattimento](IT-UO-Topic-combat) | Attacco, modalità di combattimento, abilità delle armi e cura delle bende. La richiesta del client e l'azione intrapresa dal server sono diverse. |
| [Magia](IT-UO-Topic-magic) | Incantesimi, abilità e movimento con la magia. Per un'azione mirata, fissare in anticipo l'obiettivo e verificare le condizioni di applicazione. |
| [Missioni e virtù](IT-UO-Topic-quests-virtues) | Richieste generali dei clienti per missioni e virtù. Le missioni del server Age of Power sono descritte in una sezione separata del Wiki. |

<a name="uo-task-journal"></a>

## Comunicazione e diario

| Sezione | Destinazione |
| --- | --- |
| [Journal](IT-UO-Topic-journal) | Cerca e attendi messaggi, indici di riga, ora, colore e autore serial. Separa le vecchie righe di registro dal messaggio che ti aspetti dopo l'azione. |
| [Parlato e chat](IT-UO-Topic-speech-chat) | Discorso dei personaggi, emozioni, canali di chat e filtri. La stampa locale dei messaggi nel client si trova nel Client UI. |
| [Gruppo](IT-UO-Topic-party) | Inviti di gruppo, membri, uscita e messaggi. Queste transazioni differiscono dal discorso generale e dallo scambio commerciale. |
| [Libri](IT-UO-Topic-books) | Lettura e modifica di libri di gioco: titolo, pagine e testo. Consultare la scheda per i numeri di pagina validi e l'effetto di registrazione. |

<a name="uo-task-client-ui"></a>

## Interfaccia e controlli del client

| Sezione | Destinazione |
| --- | --- |
| [Cliente UI](IT-UO-Topic-client-ui) | Visualizzazione di messaggi, finestre di servizio, visualizzazione di oggetti e apertura di IDE. Questi passaggi non sostituiscono l'invio della voce al server. |
| [Finestre Gump](IT-UO-Topic-gumps) | Lettura delle finestre del server e invio di risposte: pulsanti, caselle di controllo, pulsanti di opzione e campi. La finestra ID, il proprietario serial e l'indice della finestra aperta non sono intercambiabili. |
| [Menu e menu contestuali](IT-UO-Topic-menus-context-menus) | Vecchi menu, menu contestuali e immissione di testo. Questi sono meccanismi separati; prendere il numero della voce dalla risposta del menù desiderato. |
| [Mouse e tastiera](IT-UO-Topic-mouse-keyboard) | Inserimento tramite mouse e tastiera. Le coordinate dello schermo, le celle del mondo e le coordinate all'interno di un gump hanno significati diversi. |
| [Sound & Ambiente visivo](IT-UO-Topic-sound-visual-environment) | Suoni, illuminazione, stagione ed effetti meteorologici del cliente. |

<a name="uo-task-client-connection"></a>

## Sessioni, profili e script

| Sezione | Destinazione |
| --- | --- |
| [Cliente e connessione](IT-UO-Topic-client-connection) | Connessione, stato di accesso al mondo, latenza, indirizzo del server ed elenco dei caratteri. |
| [Proxy](IT-UO-Topic-proxy) | Nomi compatibili API per i proxy. La semplice presenza di un nominativo in anagrafica non prova il supporto al trasporto: le effettive restrizioni sono indicate su ciascuna tessera. |
| [Profili e configurazione](IT-UO-Topic-profiles-configuration) | Profili, salvataggio delle impostazioni, valori globali e tasti di scelta rapida. Il valore di runtime globale e la variabile di procedura locale hanno durate diverse. [UO.GetGlobalShared](IT-API-UO-GetGlobalShared) · [UO.SetGlobalShared](IT-API-UO-SetGlobalShared). |
| [Script e runtime](IT-UO-Topic-scripts-runtime) | Avvia, metti in pausa, interrompi script e procedure, informazioni sull'istanza, eventi e attesa. Terminate e StopScript operano a diversi livelli di esecuzione. |
| [Registra/Riproduci](IT-UO-Topic-record-playback) | Registra e ripeti le azioni supportate. La composizione delle restrizioni di registrazione e riproduzione dipende dall'implementazione dei comandi. |

<a name="uo-task-http"></a>

## Dati, integrazioni e diagnostica

| Sezione | Destinazione |
| --- | --- |
| [HTTP](IT-UO-Topic-http) | HTTP-query e lettura della risposta. Il codice di stato, l'intestazione e il corpo della risposta sono dati separati. [UO.Messenger](IT-UO-Topic-http#uo-messenger) - messaggi di testo su Telegram, Discord e Viber. |
| [File/JSON/Dati](IT-UO-Topic-files-json-data) | File, array e raccolte JSON, C# e helper UO compatibili. Le funzioni integrate C# sono scritte senza UO. |
| [Conversione e compatibilità](IT-UO-Topic-conversion-compatibility) | Converte numeri, serial e formati di script legacy. Un nome compatibile può avere restrizioni o un'operazione esplicitamente vietata: questo è indicato sulla carta. |
| [Localizzazione](IT-UO-Topic-localization) | Recupero del testo cliloc localizzato e informazioni sulla codifica. I nomi dei comandi API non vengono tradotti quando si cambia la lingua. |
| [Diagnostica e Introspezione](IT-UO-Topic-diagnostics-introspection) | Ispezione di oggetti, piastrelle e gump, controllo di nomi, parametri e firme API. La presenza di una firma non conferma la possibilità di un'azione di gioco nello stato attuale. [Info / Hide / Mount / Global](IT-Information-and-Shared-Globals). |

<!-- EXECUTION-OWNERSHIP -->

## Stato di esecuzione e impostazioni di gioco

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

La casella grafica C# IDE controlla l’editor, non l’esecuzione del motore. L’autorizzazione esplicita del modulo di sessione in Manager è un controllo separato.

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings)
