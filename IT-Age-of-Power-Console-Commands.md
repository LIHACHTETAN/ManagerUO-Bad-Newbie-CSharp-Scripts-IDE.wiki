# Age of Power — comandi console dei giocatori

<!-- LOCALIZED-NAVIGATION:START -->
**Navigazione:**
- [Guida](Manual-IT)
- [Installazione](IT-Installation)
- [Bad Newbie](IT-Bad-Newbie)
- [Runtime e IDE Basic](IT-Basic)
- [AutoLoad e macro](IT-AutoLoad)
- [Manuale API](IT-API-Manual)
- [Runtime API completa](Runtime-API-Manual)
- [Compilazione e test](IT-Build-and-Testing)
- [Risoluzione dei problemi](IT-Troubleshooting)
- [Lingue](Languages)

**Age of Power:**
- [Panoramica](IT-Age-of-Power)
- [Comandi del server](IT-Age-of-Power-Console-Commands)
- [Missioni](IT-Age-of-Power-Quests)
- [Artigianato](IT-Age-of-Power-Crafting)
- [Risorse](IT-Age-of-Power-Resources)
- [Catalogo oggetti](IT-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->

## Che cosa sono questi comandi

I comandi di Age of Power sono frasi pronunciate dal personaggio nel gioco. ClassicUO le invia al server come normali pacchetti vocali e il server decide se una stringa è un comando o un normale messaggio. Non fanno parte dell'API di Basic IDE Runtime e non devono essere aggiunti al [Manuale API Basic](IT-API-Manual).

Usa il normale apostrofo ASCII `'` come prefisso, così i comandi possono essere copiati senza problemi.

### Inserimento manuale

Apri la riga di inserimento nel gioco, digita il comando completo e premi `Enter`:

```text
'pc status
```

### Chiamare un comando da uno script Basic

Usa `UO.Say` affinché la stringa venga inviata al server come parlato:

```basic
SUB Main()
    UO.Say("'pc status")
END SUB
```

Non usare la chiamata locale `UO.Exec(...)` per un comando del server: è destinata ai comandi di Basic Runtime.

## Comandi principali

| Comando o frase | Funzione |
| --- | --- |
| `bank` | Apre il forziere bancario personale del personaggio quando viene usato vicino a un banchiere. |
| `guards` | Chiama una guardia contro un Murderer o Criminal mentre ci si trova in una Guard Zone cittadina. |

## Venditori

Sostituisci `<name>` con il nome esatto del venditore NPC.

| Comando o frase | Funzione e condizioni |
| --- | --- |
| `<name> buy` | Apre l'elenco delle merci dell'NPC vicino. |
| `<name> sell` | Mostra gli oggetti nello zaino che l'NPC è disposto ad acquistare. |
| `<name> balance` | Mostra il saldo finanziario del proprio venditore. |
| `<name> gold` | Riscuote l'oro guadagnato dal proprio venditore. |
| `<name> deed` | Rimuove il proprio venditore; richiede 40 000 gold sul conto bancario e trasferisce in banca gli oggetti invenduti. |
| `'pc allprice` | Imposta un prezzo per tutte le merci nella borsa. |

## Comandi generali

| Comando | Funzione |
| --- | --- |
| `'time` | Mostra l'ora attuale. |
| `'name` | Mostra il nome. |
| `'where` | Mostra le coordinate attuali del personaggio. |
| `'changepack` | Cambia lo zaino principale; il nuovo zaino deve trovarsi dentro quello attuale. |
| `'rstats <radius>` | Mostra il numero di oggetti entro il raggio specificato. |
| `'allnames` | Non è indicata alcuna descrizione. |
| `'resend` | Aggiorna lo schermo; è consigliato quando le texture vengono visualizzate in modo errato. |

## Comunicazione

| Comando o prefisso | Funzione |
| --- | --- |
| `! <text>` | Urla. Portata: `SumStat / 10` passi. |
| `; <text>` | Sussurra. Portata: alcuni passi oppure `SumStat / 100`. |
| `'asay <text>` | Invia un messaggio a tutti i membri delle gilde alleate. |
| `'gsay <text>` | Invia un messaggio ai membri online della propria gilda. |
| `'rsay <text>` | Invia un messaggio ai membri della propria razza: hobbit, elfi, nani, drow, vampiri e orchi. |

## Comandi di crafting

| Comando | Funzione |
| --- | --- |
| `'pc craft <number>` | Dopo un tentativo riuscito, ripete la produzione dell'oggetto selezionato per il numero di volte specificato. |
| `'craftcreate 0` | Distrugge gli oggetti creati come modalità di allenamento che risparmia risorse. |
| `'craftcreate 1` | Torna a conservare gli oggetti creati. |
| `'pc craft pack` | Seleziona la borsa per gli oggetti creati. Limite: 241 oggetti per borsa. |

## Personaggio e abilità

| Comando | Funzione |
| --- | --- |
| `'pc heal self` | Usa le bende sul proprio personaggio. |
| `'pc heal lt` | Usa le bende sull'ultimo bersaglio. |
| `'pc quaf <type>` | Beve il tipo di pozione specificato: `agile`, `cure`, `expl`, `heal`, `ns`, `posion`, `refresh`, `str`, `mana` oppure `lsd`. Tra le grafie accettate figurano `quaf` e `posion`. |
| `'pc follow start` | Seleziona un bersaglio da seguire; richiamandolo si interrompe il movimento. |
| `'pc recharge on` / `'pc recharge off` | Abilita o disabilita la ricarica delle rune durante Mark. Probabilità: 30%. |
| `'pc repeat on` / `'pc repeat off` | Abilita o disabilita la ripetizione automatica della raccolta di risorse. |
| `'pc autoarm on` / `'pc autoarm off` | Abilita o disabilita il riarmo automatico dopo `pc heal` e `pc quaf`. |
| `'pc mine <direction>` | Estrae minerale nella direzione selezionata rispetto al personaggio: `center\|n\|s\|e\|w\|ne\|se\|sw\|ne`. |
| `'pc <skill>` | Usa un'abilità tramite il nome completo o una delle abbreviazioni nella tabella seguente. |

### Nomi e abbreviazioni delle abilità

| Abilità | Forme accettate |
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
| Item Identification | `ITEMID`, `II` |
| Meditation | `MEDITATION`, `MED` |
| Peacemaking | `PEACEMAKING`, `PM` |
| Poisoning | `POISONING`, `POISON` |
| Provocation | `PROVOCATION`, `PROV` |
| Remove Trap | `REMOVETRAPS`, `RTRAP`, `REMOVET`, `RT` |
| Spirit Speak | `SPIRITSPEAK`, `SPIRITS`, `SPIRIT`, `SS` |
| Stealing | `STEALING`, `STEAL` |
| Stealth | `STEALTH`, `STLTH` |
| Taste Identification | `TASTEID`, `TASTE` |
| Tracking | `TRACKING`, `TRACK` |

## Prigione e statistiche

| Comando o frase | Funzione |
| --- | --- |
| `jail time left` | Mostra in secondi il tempo di detenzione rimanente mentre il personaggio è in prigione. |
| `i want to be weakened` | Riduce Strength di un punto vicino a un NPC umanoide blu. |
| `i want to be slower` | Riduce Dexterity di un punto vicino all'NPC appropriato. |
| `i want to be stupid` | Riduce Intelligence di un punto vicino all'NPC appropriato. |
| `i want to lock my <str\|dex\|int>` | Blocca la crescita della statistica selezionata. |
| `i want to unlock my <str\|dex\|int>` | Sblocca la crescita della statistica selezionata. |

Il server può elaborare con ritardo diversi comandi ripetuti per ridurre le statistiche. Non ripeterne uno alla cieca: cinque ripetizioni possono ridurre la statistica di cinque punti.

## Controllo degli animali

Sostituisci `<name>` con il nome dell'animale.

| Frase | Funzione |
| --- | --- |
| `<name> come` | Chiama a sé l'animale. |
| `<name> kill` | Ordina all'animale di attaccare il bersaglio selezionato. |
| `<name> follow` | Ordina all'animale di seguire il proprietario. |
| `<name> stop` | Ferma l'animale. |
| `<name> release` | Libera l'animale. |
| `<name> transfer` | Trasferisce l'animale a un altro proprietario tramite il cursore di selezione. |

## Controllo della casa

Pronuncia queste frasi all'interno della casa e seleziona l'oggetto richiesto con il cursore che compare.

| Frase | Funzione |
| --- | --- |
| `I wish to lock this down` | Blocca un oggetto nella casa. |
| `I wish to secure this` | Rende un contenitore accessibile solo al proprietario e agli amici. |
| `I wish to release this` | Libera un oggetto bloccato o protetto. |
| `I wish to remove this` | Rimuove l'oggetto della casa selezionato secondo le regole del server. |

## Controllo della nave

| Frase | Funzione |
| --- | --- |
| `Forward` | Avvia il movimento in avanti. |
| `Backward` | Avvia il movimento all'indietro. |
| `Turn left` | Gira a sinistra. |
| `Turn right` | Gira a destra. |
| `Turn around` | Fa ruotare la nave di 180 gradi. |
| `One left` | Sposta la nave di una casella a sinistra. |
| `One right` | Sposta la nave di una casella a destra. |
| `Drop anchor` | Getta l'ancora e ferma la nave. |
| `Raise anchor` | Solleva l'ancora. |
| `Convert to deed` | Riconverte la nave in un deed. |

## Conto bancario

Questi comandi funzionano vicino a un banchiere.

| Comando | Funzione e condizioni |
| --- | --- |
| `'bank add` | Seleziona l'oro e lo deposita sul conto bancario; la commissione è dell'1%. |
| `'bank withdraw` | Preleva oro dal conto; la commissione è del 4%. |
| `'bank balance` | Mostra il saldo del conto. |
| `'bank bill <number>` | Crea un assegno per l'importo specificato; il costo è di 250 gold. |

## Gilda

Questi comandi funzionano vicino alla guild stone.

| Comando | Funzione e condizioni |
| --- | --- |
| `'guild cloak 1` | Acquista un mantello di gilda normale; il prezzo è di 1 000 gold, di cui il 50% viene versato nella tesoreria. |
| `'guild cloak 2` | Acquista un mantello con `+5` physical defence e `+5` a tutte le magic resistances; il prezzo è di 10 000 gold, di cui il 50% viene versato nella tesoreria. |
| `'guild cloak 3` | Ha le stesse proprietà e lo stesso prezzo della variante 2. |
| `'guild cloak 4` | Acquista un mantello con `+9` physical defence e `+9` a tutte le magic resistances; il prezzo è di 100 000 gold, di cui il 50% viene versato nella tesoreria. |
| `'guild cloak 5` | Ha le stesse proprietà e lo stesso prezzo della variante 2. |
| `'guild pay` | Paga la tassa della gilda. |
| `'guild pay 0` | Paga l'intero saldo dovuto. |
| `'guild pay <number>` | Paga l'importo specificato. |
| `'guild balance` | Mostra il saldo della tesoreria della gilda. |

### Solo Guild Master

| Comando | Funzione e condizioni |
| --- | --- |
| `'guild tax` | Riscuote da tutti i membri la tassa configurata. |
| `'guild tax <number>` | Imposta la tassa per tutti i membri. |
| `'guild tax <number> <serial>` | Imposta la tassa per un singolo personaggio. |
| `'guild showtax` | Mostra la tabella dei saldi dovuti. |
| `'guild withdraw <number>` | Preleva denaro dalla tesoreria sotto forma di assegno. Minimo: 1 000 gold; costo dell'assegno: 250 gold. |

## Altri comandi del personaggio

| Comando | Funzione |
| --- | --- |
| `'pc status` | Mostra karma, fama, uccisioni, sazietà e resistenze magiche. |
| `'pc net` | Apre le impostazioni per visualizzare messaggi e oggetti del server. |
| `'pc net all on` / `'pc net all off` | Abilita o disabilita tutti i messaggi di sistema. |
| `'pc norrobe on` / `'pc norrobe off` | Abilita o disabilita la resurrezione con una resurrection robe. La grafia `norrobe` è mantenuta senza correzioni. |
| `'pc lock <password>` | Blocca l'accesso bancario del personaggio. Non inserire né memorizzare la password nella Wiki o in uno script. |
| `'pc unlock <password>` | Sblocca l'accesso bancario. Non inserire né memorizzare la password nella Wiki o in uno script. |

Vedi anche: [Age of Power](IT-Age-of-Power), [quest](IT-Age-of-Power-Quests), [crafting e risorse](IT-Age-of-Power-Crafting), [guida in italiano](Manual-IT).

<!-- LOCALIZED-NAVIGATION:START -->
**Navigazione:**
- [Guida](Manual-IT)
- [Installazione](IT-Installation)
- [Bad Newbie](IT-Bad-Newbie)
- [Runtime e IDE Basic](IT-Basic)
- [AutoLoad e macro](IT-AutoLoad)
- [Manuale API](IT-API-Manual)
- [Runtime API completa](Runtime-API-Manual)
- [Compilazione e test](IT-Build-and-Testing)
- [Risoluzione dei problemi](IT-Troubleshooting)
- [Lingue](Languages)

**Age of Power:**
- [Panoramica](IT-Age-of-Power)
- [Comandi del server](IT-Age-of-Power-Console-Commands)
- [Missioni](IT-Age-of-Power-Quests)
- [Artigianato](IT-Age-of-Power-Crafting)
- [Risorse](IT-Age-of-Power-Resources)
- [Catalogo oggetti](IT-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->
