[Українська](Settings-Enhanced-Map) · [Русский](RU-Settings-Enhanced-Map) · [English](EN-Settings-Enhanced-Map) · [Deutsch](DE-Settings-Enhanced-Map) · [Français](FR-Settings-Enhanced-Map) · [Italiano](IT-Settings-Enhanced-Map) · [Español](ES-Settings-Enhanced-Map) · [繁體中文](ZH-TW-Settings-Enhanced-Map) · [日本語](JA-Settings-Enhanced-Map) · [한국어](KO-Settings-Enhanced-Map)

# EnhancedMap: server, partecipanti e mappa condivisa

Le mappe integrate in Manager e Full Client si collegano a un server EnhancedMap compatibile. Le due applicazioni condividono i profili dei server, i dati della mappa e la connessione al server della mappa.

Quando la finestra attiva è Manager, EnhancedMap invia le coordinate del personaggio del profilo selezionato. Quando è attiva una finestra di gioco di Full Client, EnhancedMap invia le coordinate del personaggio di quella finestra. Il cambio di sorgente mantiene la connessione al server della mappa. In Manager puoi selezionare un personaggio connesso anche a finestra di gioco chiusa.

## Connessione

1. In Manager apri la sezione di connessione sulla mappa. In Full Client fai clic con il pulsante destro sulla mappa e seleziona **Server EnhancedMap**. In Full Client le impostazioni di connessione, l’elenco dei profili e i sottomenu riprendono lo stile scuro e semitrasparente del menu contestuale. Aggiungi un profilo server.
2. Inserisci nome del profilo, indirizzo, porta e nome utente del server della mappa, poi salva. La porta tipica è 8887; usa quella del tuo server.
3. Inserisci la password e collegati. Le credenziali sono fornite dall’amministratore del server della mappa.
4. Se necessario abilita salvataggio password, connessione automatica e riconnessione, indicando l’intervallo.

Puoi aprire le impostazioni di EnhancedMap durante il gioco. Manager verifica i dati correnti del profilo server selezionato quando legge la password salvata.

## Partecipanti, camera e messaggi

- L’elenco mostra gli utenti della stessa stanza. Salute, stamina e mana ricevuti sono visualizzati separatamente.
- Mostra sulla mappa centra la vista; il tracciamento sposta la camera seguendo un partecipante. Per muovere il personaggio usa l’azione di movimento della mappa.
- Fai clic con il pulsante destro sulla mappa e scegli **Vai alla posizione**. La finestra scura e semitrasparente accetta `X,Y`, `X,Y,Z` o le coordinate del sestante. **Mostra coordinate** centra la mappa. **Cammina verso le coordinate** e **Corri verso le coordinate** spostano il personaggio.
- La chat invia testo ai partecipanti. Le etichette condivise contengono coordinate, mappa e descrizione; puoi eliminare le tue etichette.
- Un avviso trasmette coordinate. Panic attiva la richiesta di aiuto nei dati del personaggio fino alla disattivazione, all’uscita dal gioco o al cambio di connessione.
- Un utente può restare collegato alla mappa dopo essere uscito dal gioco. La posizione azzerata 0,0 non viene disegnata.

## Salvataggio e compatibilità

Le impostazioni sono in `Game Manager/Enhanced Map/connections.json`. Le password di connessione sono protette per l’utente Windows attuale e salvate nella stessa cartella portatile. Reinseriscile su un altro computer. I profili server sono condivisi; il server selezionato appartiene al singolo profilo personaggio.

Sono supportati i protocolli binari EnhancedMap 2 e 3. Per un server incompatibile vengono mostrate causa e soluzione. Il testo del protocollo usa Latin-1: sostituisci i caratteri non supportati. Importa Definitions, Icon e Maps dalla sezione dati della mappa; le immagini non valide hanno una diagnosi specifica.

## Comandi del server

Il ruolo minimo è 1 per amministratore della stanza e 2 per amministratore del server. Le password per adduser, addroom, setpassword e setroompassword vanno nel campo mascherato separato e non sono incluse nei parametri testuali della tabella. Il server verifica le autorizzazioni.

| Comando | Parametri testuali | Ruolo minimo |
| --- | --- | --- |
| `adduser` | utente stanza livello | 1 |
| `removeuser` | utente | 1 |
| `addroom` | stanza | 2 |
| `removeroom` | stanza | 2 |
| `setpassword` | utente | 1 |
| `setroom` | utente stanza | 2 |
| `allusersonline` | — | 2 |
| `userinfo` | utente | 2 |
| `kick` | utente | 1 |
| `ban` | utente | 1 |
| `enableuser` | utente | 1 |
| `allusersinroom` | stanza (facoltativa) | 1 |
| `allusers` | — | 2 |
| `statistics` | — | 2 |
| `setprivileges` | utente livello | 2 |
| `setloginsys` | 0 oppure 1 | 2 |
| `setroompassword` | stanza | 2 |
| `getroompassword` | stanza | 2 |
| `allrooms` | — | 2 |
| `getport` | — | 2 |
| `setkicktime` | secondi | 2 |
| `setmaxusersconnection` | quantità | 2 |
| `sendmsg` | messaggio | 2 |

sendmsg dipende dalla versione del server. Il server stabilisce anche regole delle stanze, account e comandi disponibili.

## Coordinate in C#

Esempio .csx breve e completo per un personaggio connesso. Non richiede una dichiarazione Main.

```csharp
var characterX = UO.GetX("self");
var characterY = UO.GetY("self");
UO.Print($"X={characterX}; Y={characterY}");
```

[UO.GetX](IT-UO-Commands-15#entry-api-uo-getx) · [UO.GetY](IT-UO-Commands-15#entry-api-uo-gety) · [C# Scripts IDE](IT-CSharp-IDE)

## Controlli della mappa Manager

Pulsanti, opzioni, connessioni, marcatori, coordinate e distanze sono riuniti sopra la mappa. L’area della mappa inizia sotto i controlli. Le finestre strette dispongono i controlli su più righe; quelle basse permettono di scorrere la barra. Menu e pannelli restano nei limiti visibili della mappa, sia nella scheda Manager sia nella finestra separata.


<!-- ENHANCEDMAP-CONTEXT-ENTRY -->
## Aprire EnhancedMap nel client grafico

In Full_Client fare clic destro nella mappa e scegliere **Server EnhancedMap** nella parte centrale del menu contestuale. Si apre la finestra esistente di connessioni, partecipanti, chat, indicatori e comandi; un’altra selezione la porta in primo piano. Il pulsante separato sopra la mappa è stato rimosso. I controlli superiori della mappa del Manager funzionano come prima.

<!-- OPTIONS-PAGE-HELP -->
In Options, Default ripristina la pagina selezionata, Apply applica le modifiche mantenendo aperta la pagina e Cancel scarta le modifiche non ancora applicate. I contenuti lunghi scorrono nella pagina e i controlli restano nei suoi limiti. Dopo aver ridimensionato la finestra di gioco con Options già aperto, chiudere e riaprire Options se occorre aggiornare la disposizione.
<!-- /OPTIONS-PAGE-HELP -->
<!-- /ENHANCEDMAP-CONTEXT-ENTRY -->

## Area della mappa

Fai clic con il pulsante destro sulla mappa e apri **Area della mappa**. Scegli 32, 64, 128, 256, 512 o 1024 caselle per lato oppure **Intera mappa**. Usa la rotellina sulla mappa per lo zoom. Il personaggio continua a essere seguito.
