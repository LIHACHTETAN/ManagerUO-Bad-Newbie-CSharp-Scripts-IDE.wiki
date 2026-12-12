[Українська](Bad-Newbie-Features) · [Русский](RU-Bad-Newbie-Features) · [English](EN-Bad-Newbie-Features) · [Deutsch](DE-Bad-Newbie-Features) · [Français](FR-Bad-Newbie-Features) · [Italiano](IT-Bad-Newbie-Features) · [Español](ES-Bad-Newbie-Features) · [繁體中文](ZH-TW-Bad-Newbie-Features) · [日本語](JA-Bad-Newbie-Features) · [한국어](KO-Bad-Newbie-Features)

# BadNewbie: panoramica delle funzionalità




La sezione **Opzioni → BadNewbie** combina le impostazioni avanzate per l'interfaccia, la visualizzazione del mondo, il movimento e l'automazione. Le modifiche vengono applicate tramite **Applica** e salvate nel profilo.

## Scorciatoie dai libri delle abilità

Trascina un’icona utilizzabile con il pulsante sinistro dal libro degli incantesimi, da quello delle abilità di combattimento o da quello delle abilità razziali. La scorciatoia staccata segue il puntatore. Rilascia il pulsante per posizionarla.

Per spostare il libro, trascina la cornice o tieni premuto `Alt` durante il trascinamento. Se il profilo richiede `Alt` per spostare le finestre, tienilo premuto anche quando trascini la cornice.

## Movimento e visibilità

- ignorare il controllo della resistenza;
- intervallo di visibilità nelle tessere;
- linea territoriale con raggio, spessore e colore variabili;
- evitamento automatico degli ostacoli;
- una fornitura di celle aggiuntive per il calcolo dell'attraversamento `1–5`.

<!-- CLIENT-AUTO-CLOSE-DOORS -->
## Chiusura automatica delle porte

In **Options → BadNewbie → Movimento e visibilità**, attiva **Close doors behind me** e imposta **Close-door delay (ms)** tra 0 e 5.000 ms. Il client tiene traccia delle porte che apre durante il movimento e invia la richiesta di chiusura dopo che il personaggio ha lasciato il passaggio. Attende che il server mostri la porta aperta e tiene conto dello spostamento del battente su un’altra casella. Se il personaggio si allontana troppo, la chiusura può essere saltata. Il ritardo predefinito è di 0 ms.

Per il movimento via script, consulta [UO.AutoCloseDoors](IT-UO-Topic-gameplay-settings#uo-autoclosedoors) e [UO.AutoCloseDoorDelayMs](IT-UO-Topic-gameplay-settings#uo-autoclosedoordelayms).

**Implementazione** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/OptionsGump.cs:3595` · `Project_Full/src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs:453` · `Project_Full/src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs:604`

## Indicatori di fusione

- impostazioni separate per il tuo personaggio;
- impostazioni separate per gli altri giocatori;
- impostazioni separate per NPC e mostri;
- posizione a sinistra, a destra, in alto o in basso;
- `0–200` lunghezza pixel e spessore regolabile;
- colore, carattere e dimensione della firma separati;
- orari per i circoli Magery e le scuole aggiuntive.

## Tipografia

Puoi configurare in modo indipendente il carattere, la dimensione e il colore per i gruppi di testo dell'interfaccia, il diario, la chat, il mondo, i nomi, i danni, i tooltip e le caste. I `.ttf`/`.otf` personalizzati vengono caricati da `Fonts`.

## Mondo in bilico

La scheda al passaggio del mouse può mostrare il nome del server, la didascalia locale, serial, graphic/body, hue, quantità, coordinate, contenitore, livello e proprietà dell'oggetto disponibili. Ritardo, layout, sfondo, trasparenza e testo regolabili.

## Info Bar

Sono supportati i parametri del gioco dei personaggi 25. Le celle vengono misurate in base al contenuto, separate da delimitatori e racchiuse quando la larghezza diminuisce. Per le armi viene mostrato l'intervallo di danno disponibile; se non sono disponibili dati, viene utilizzato `N/A` anziché un valore fittizio.

## Automazione degli articoli

- AutoLoot;
- AutoBuy;
- AutoSell;
- regole per graphic, hue, quantità, prezzo e nome;
- selezionando un oggetto attraverso il target del gioco.

## Impostazioni sperimentali

Il salvataggio dei flag viene effettuato tramite **Applica**. Questo gruppo include anche la gestione dei tasti di scelta rapida standard, l'apertura automatica delle porte, il movimento automatico dei clic e altre funzioni client aggiuntive.

Maggiori dettagli:

- [Caratteri e colori](IT-Typography-and-Fonts)
- [Carte al passaggio del mouse è Info Barra](IT-Hover-Cards-and-Info-Bar)
- [Indicatori di lancio e movimento](IT-Cast-Indicators-and-Movement)
- [Impostazioni e Profili](IT-Settings-and-Profiles)

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [API](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes)

## Indicatori di bende e pozioni

Apri Options → BadNewbie → Indicatori di bende e pozioni per attivazione, colori e durate. La posizione comune si imposta sopra in Indicatori di lancio → Posizione del mio indicatore: sinistra, destra, sopra o sotto. La lunghezza 0 nasconde tutte le barre. Barre attive e didascalie rimangono separate.

La benda avvia la stima del tempo di cura dopo la scelta del paziente. La pozione mostra l’uso per la durata impostata. Entrambe funzionano senza un incantesimo attivo. Manager salva gli stessi parametri BadNewbie nel profilo selezionato.

<!-- CLIENT-ACTION-INDICATOR-LIMITS -->
Ogni cursore accetta da 100 a 20.000 ms. In un nuovo profilo, le durate predefinite sono 6.000 ms per le bende e 1.000 ms per le pozioni. Le impostazioni controllano la durata delle barre. I tempi di cura e di riutilizzo sono stabiliti dal server.

**Implementazione** `Project_Full/src/ClassicUO.Client/Game/Constants.cs:89` · `Project_Full/src/ClassicUO.Client/Configuration/Profile.cs:452` · `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/OptionsGump.cs:3759`

## Case dei giocatori sulla mappa

Attiva Loaded house footprints nel menu della mappa del client, oppure Case caricate in Manager. I contorni delle case normali e personalizzate ricevute dal server includono vuoti interni e modifiche della forma. Le due mappe condividono questi dati.

Le case lontane non ancora trasmesse dal server sono sconosciute. Una connessione EnhancedMap scambia i dati supportati dei partecipanti e non scarica automaticamente tutte le case del mondo.
