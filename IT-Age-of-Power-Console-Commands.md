[Українська](Age-of-Power-Console-Commands) · [Русский](RU-Age-of-Power-Console-Commands) · [English](EN-Age-of-Power-Console-Commands) · [Deutsch](DE-Age-of-Power-Console-Commands) · [Français](FR-Age-of-Power-Console-Commands) · [Italiano](IT-Age-of-Power-Console-Commands) · [Español](ES-Age-of-Power-Console-Commands) · [繁體中文](ZH-TW-Age-of-Power-Console-Commands) · [日本語](JA-Age-of-Power-Console-Commands) · [한국어](KO-Age-of-Power-Console-Commands)

# Age of Power: squadre di giocatori su console

[Age of Power](IT-Age-of-Power) · [Fonti](IT-Age-of-Power-Sources)

[Cosa sono questi comandi](#quali-sono-questi-comandi) · [Comandi di base](#comandi-di-base) · [Commercianti](#mercanti) · [Comandi generali](#comandi-generali) · [Comunicazione](#comunicazione) · [Creazione](#mestiere) · [Carattere e abilità](#carattere-e-abilità) · [Prigione e statistiche](#prigione-e-statistiche) · [Gestione animali](#gestione-degli-animali) · [Gestione casa](#gestione-della-casa) · [Gestione nave](#controllo-della-nave) · [Conto bancario](#conto-bancario) · [Gilda](#gilda) · [Altri comandi carattere](#altri-comandi-dei-personaggi)


> L'elenco è normalizzato per la copia e non descrive l'implementazione interna del server.

## Quali sono questi comandi?

I comandi Age of Power sono frasi che il personaggio dice nel gioco. ClassicUO li invia al server come un normale pacchetto vocale e il server decide se la linea è un comando o un normale messaggio vocale. Non sono inclusi nel Runtime API C# Scripts IDE e non devono essere aggiunti al [Manuale Runtime API](IT-Runtime-API-Manual).

Nell'elenco originale, il carattere tipografico `‘` viene utilizzato come prefisso. Per la copia, qui viene utilizzato il solito ASCII-apostrofo `'`.

### Inserimento manuale

Apri la riga di input del gioco, scrivi l'intero comando e premi `Enter`:

```text
'pc status
```


Usa `UO.Say` per assicurarti che la linea venga inviata al server come discorso:




## Comandi di base

| Comando/frase | Destinazione |
| --- | --- |
| `bank` | Vicino al banchiere apre una cassaforte personale. |
| `guards` | Nella zona di guardia della città viene chiamata una guardia contro l'assassino e il criminale. |

## Mercanti

Sostituisci `<имя>` con il nome esatto del commerciante NPC.

| Comando/frase | Scopo e condizioni |
| --- | --- |
| `<имя> buy` | Apri un elenco di prodotti NPC nelle vicinanze. |
| `<имя> sell` | Mostra gli articoli da backpack che NPC è pronto per l'acquisto. |
| `<имя> balance` | Scopri la situazione finanziaria del tuo commerciante. |
| `<имя> gold` | Prendi l'oro guadagnato dal tuo commerciante. |
| `<имя> deed` | Rimuovi il tuo commerciante; il requisito 40 000 oro viene specificato nel conto bancario e gli articoli invenduti vengono spostati in banca. |
| `'pc allprice` | Imposta un prezzo per tutti gli articoli nella borsa. |

## Comandi generali

| Squadra | Destinazione |
| --- | --- |
| `'time` | Mostra l'ora corrente. |
| `'name` | Mostra nome. |
| `'where` | Mostra le coordinate attuali del personaggio. |
| `'changepack` | Cambia principale backpack; il nuovo backpack deve essere in quello attuale. |
| `'rstats <radius>` | Mostra il numero di cose in un dato raggio. |
| `'allnames` | Il comando è presente nell'elenco, ma non vi è indicata la sua descrizione. |
| `'resend` | Aggiorna schermata; nell'help è consigliato per errori di visualizzazione delle texture. |

## Comunicazione

| Comando/prefisso | Destinazione |
| --- | --- |
| `! <текст>` | Urla: urla. Intervallo - `SumStat / 10` passi. |
| `; <текст>` | Sussurrare: sussurrare. Portata: diversi passi o `SumStat / 100`. |
| `'asay <текст>` | Messaggio a tutti i membri delle gilde alleate. |
| `'gsay <текст>` | Invia un messaggio ai membri della tua gilda che sono online. |
| `'rsay <текст>` | Un messaggio ai membri della propria razza; Sono elencati hobbit, elfi, nani, drow, vampiri e orchi. |

## Mestiere

| Squadra | Destinazione |
| --- | --- |
| `'pc craft <число>` | Dopo un tentativo riuscito, ripetere la produzione dell'articolo selezionato per il numero di volte specificato. |
| `'craftcreate 0` | Distruggi le cose create; la descrizione la definisce come una modalità di risparmio di risorse durante l'addestramento. |
| `'craftcreate 1` | Lascia di nuovo le cose create. |
| `'pc craft pack` | Seleziona una borsa per riporre gli oggetti creati. Limite: 241 articolo per bagaglio. |

## Carattere e abilità

| Squadra | Destinazione |
| --- | --- |
| `'pc heal self` | Concediti delle bende. |
| `'pc heal lt` | Trattare con le ultime bende bersaglio. |
| `'pc quaf <тип>` | Bevi il tipo di pozione indicato. Tipi disponibili: `agile`, `cure`, `expl`, `heal`, `ns`, `posion`, `refresh`, `str`, `mana`, `lsd`. Il comando viene inserito esattamente come `quaf` e il tipo di veleno viene inserito come `posion`. |
| `'pc follow start` | Scegli un obiettivo da seguire; una chiamata ripetuta smette di seguire. |
| `'pc recharge on` / `'pc recharge off` | Abilita o disabilita la modalità di ricarica delle rune per Mark. la probabilità indicata è 30%. |
| `'pc repeat on` / `'pc repeat off` | Abilita o disabilita l'estrazione delle risorse con ripetizione automatica. |
| `'pc autoarm on` / `'pc autoarm off` | Abilita o disabilita l'equipaggiamento automatico delle armi dopo `pc heal` e `pc quaf`. |
| `'pc mine <направление>` | Estrai il minerale nella direzione selezionata rispetto al personaggio. L'elenco è scritto come `center\|n\|s\|e\|w\|ne\|se\|sw\|ne`; la ripetizione `ne` viene mantenuta perché l'opzione `nw` non è specificata. |
| `'pc <skill>` | Utilizzare l'abilità con il nome completo o con l'abbreviazione specificata dalla tabella seguente. |

### Nomi e abbreviazioni delle abilità

| Abilità | Opzioni valide |
| --- | --- |
| Anatomy | `ANATOMY`, `ANAT` |
| Animal Lore | `ANIMALLORE`, `ANLORE`, `ANL` |
| Animal Taming | `TAMING`, `TAME` |
| Arms Lore | `ARMSLORE`, `ARLORE`, `ARL` |
| Begging | `BEGGING`, `BEG` |
| Blacksmithing | `BLACKSMITHING`, `BLACKSMITH`, `BS` |
| Cartography | `CARTOGRAPHY`, `CT`, `CART` |
| Detecting Hidden | `DETECTINGHIDDEN`, `DETECTH`, `DH` |
| Enticement | `ENTICEMENT`, `ENT` |
| Evaluating Intelligence | `EVALUATINGINTEL`, `EVALINT`, `EI` |
| Forensic Evaluation | `FORENSICS`, `FR` |
| Hiding | `HIDING`, `HIDE` |
| Inscription | `INSCRIPTION`, `INSCRIPT`, `INSCR` |
| Identificazione articolo | `ITEMID`, `II` |
| Meditation | `MEDITATION`, `MED` |
| Peacemaking | `PEACEMAKING`, `PM` |
| Poisoning | `POISONING`, `POISON` |
| Provocation | `PROVOCATION`, `PROV` |
| Remove Trap | `REMOVETRAPS`, `RTRAP`, `REMOVET`, `RT` |
| Spirit Speak | `SPIRITSPEAK`, `SPIRITS`, `SPIRIT`, `SS` |
| Stealing | `STEALING`, `STEAL` |
| Stealth | `STEALTH`, `STLTH` |
| Identificazione del gusto | `TASTEID`, `TASTE` |
| Tracking | `TRACKING`, `TRACK` |

## Prigione e statistiche

| Comando/frase | Destinazione |
| --- | --- |
| `jail time left` | Mentre sei in prigione, mostra il tempo rimanente in secondi. |
| `i want to be weakened` | Diminuisci Strength di uno vicino all'umanoide blu NPC. **Importante:** la pagina stampa l'opzione `weaked`, e nella descrizione - `weakened`; L'esatta versione accettata dal server dovrebbe essere controllata nel gioco. |
| `i want to be slower` | Diminuire Dexterity di uno vicino al NPC appropriato. |
| `i want to be stupid` | Diminuire Intelligence di uno vicino al NPC appropriato. |
| `i want to lock my <str\|dex\|int>` | Blocca la crescita della statistica selezionata. |
| `i want to unlock my <str\|dex\|int>` | Sblocca la crescita della statistica selezionata. |

Il server potrebbe elaborare più tentativi del comando di downgrade con un ritardo. Non ripeterlo ciecamente: c'è un avvertimento che cinque ripetizioni possono ridurre la statistica di cinque unità.

## Gestione degli animali

Sostituisci `<имя>` con il nome del tuo animale domestico.

| Frase | Destinazione |
| --- | --- |
| `<имя> come` | Chiama il tuo animale domestico. |
| `<имя> kill` | Ordina un attacco sul bersaglio selezionato. |
| `<имя> follow` | Ordine di seguire il proprietario. |
| `<имя> stop` | Ferma l'animale. |
| `<имя> release` | Rilascia l'animale. |
| `<имя> transfer` | Trasferisci il tuo animale domestico a un altro proprietario tramite target. |

## Gestione della casa

Pronuncia frasi all'interno della tua casa e seleziona l'oggetto desiderato dal bersaglio che appare.

| Frase | Destinazione |
| --- | --- |
| `I wish to lock this down` | Metti al sicuro l'oggetto in casa. |
| `I wish to secure this` | Rendi il contenitore accessibile solo al proprietario e agli amici. |
| `I wish to release this` | Sblocca o proteggi. |
| `I wish to remove this` | Elimina l'elemento selezionato nella casa secondo le regole del server. |

## Controllo della nave

| Frase | Destinazione |
| --- | --- |
| `Forward` | Inizia ad andare avanti. |
| `Backward` | Inizia a muoverti all'indietro. |
| `Turn left` | Girare a sinistra. |
| `Turn right` | Girare a destra. |
| `Turn around` | Girati di 180 gradi. |
| `One left` | Sposta una cella a sinistra. |
| `One right` | Sposta una cella a destra. |
| `Drop anchor` | Getta l'ancora e fermati. |
| `Raise anchor` | Alzare l'ancora. |
| `Convert to deed` | Porta la nave all'opera. |

## Conto bancario

Queste squadre lavorano vicino al banchiere.

| Squadra | Scopo e condizioni |
| --- | --- |
| `'bank add` | Scegli l'oro e depositalo sul tuo conto bancario; la tariffa indicata è 1%. |
| `'bank withdraw` | Prelevare oro dal conto; la tariffa indicata è 4%. |
| `'bank balance` | Mostra il saldo del conto. |
| `'bank bill <число>` | Creare un assegno per l'importo specificato; Il prezzo indicato è 250 oro. |

## Gilda

Le squadre lavorano vicino alla pietra della gilda.

| Squadra | Scopo e condizioni |
| --- | --- |
| `'guild cloak 1` | Acquista un normale mantello della gilda; il prezzo indicato è 1 000 oro, 50% - al tesoro. |
| `'guild cloak 2` | Acquista mantello con `+5` difesa fisica e `+5` a tutta la resistenza magica; il prezzo indicato è 10 000 oro, 50% - al tesoro. |
| `'guild cloak 3` | Ha le stesse proprietà e prezzo dell'opzione 2. |
| `'guild cloak 4` | Acquista mantello con `+9` difesa fisica e `+9` a tutta la resistenza magica; il prezzo indicato è 100 000 oro, 50% - al tesoro. |
| `'guild cloak 5` | Ha le stesse proprietà e prezzo dell'opzione 2. |
| `'guild pay` | Paga la tassa della gilda. |
| `'guild pay 0` | Salda tutti i debiti. |
| `'guild pay <число>` | Paga l'importo specificato. |
| `'guild balance` | Mostra lo stato del tesoro della gilda. |

### Solo per il Maestro della Gilda

| Squadra | Scopo e condizioni |
| --- | --- |
| `'guild tax` | Rimuovere la tassa stabilita da tutti i partecipanti. |
| `'guild tax <число>` | Imposta una tassa per tutti i partecipanti. |
| `'guild tax <число> <serial>` | Imposta una tassa per un personaggio specifico. |
| `'guild showtax` | Mostra la tabella dei debiti. |
| `'guild withdraw <число>` | Prelevare denaro dal tesoro tramite assegno. Minimo - 1 000 oro; il costo dell'assegno è 250 oro. |

## Altri comandi dei personaggi

| Squadra | Destinazione |
| --- | --- |
| `'pc status` | Mostra karma, fama, uccisioni, sazietà e resistenza magica. |
| `'pc net` | Apre una serie di impostazioni per la visualizzazione dei messaggi e degli oggetti del server. |
| `'pc net all on` / `'pc net all off` | Abilita o disabilita tutti i messaggi di sistema. |
| `'pc norrobe on` / `'pc norrobe off` | Abilita o disabilita la resurrezione nella veste della resurrezione. L'ortografia `norrobe` è stata mantenuta senza correzioni. |
| `'pc lock <пароль>` | Blocca l'accesso di un personaggio alla banca. La password non può essere pubblicata o archiviata nel Wiki/script. |
| `'pc unlock <пароль>` | Sblocca l'accesso alla banca. La password non può essere pubblicata o archiviata nel Wiki/script. |

Vedi anche: [Age of Power](IT-Age-of-Power), [missioni](IT-Age-of-Power-Quests), [creazioni e risorse](IT-Age-of-Power-Crafting), [sicurezza e regole](IT-Security-and-Server-Rules).

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [API](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes)
