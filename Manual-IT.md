# ClassicUO — Guida italiana

<!-- LOCALIZED-NAVIGATION:START -->
## Avvio rapido

- [Pagina principale](Manual-IT)
- [Informazioni sul progetto](Manual-IT)
- [Installazione](IT-Installation)
- [Edizioni e contenuto del pacchetto](Manual-IT)
- [Lingue](Languages)

## ClassicUO / Bad Newbie

- [Funzionalità di Bad Newbie](IT-Bad-Newbie)
- [Caratteri e colori](IT-Bad-Newbie)
- [Hover Cards e Info Bar](IT-Bad-Newbie)
- [Lancio e movimento](IT-Bad-Newbie)
- [Localizzazione](IT-Bad-Newbie)
- [Impostazioni e profili](IT-Bad-Newbie)

## Age of Power

- [Panoramica del mondo](IT-Age-of-Power)
- [Comandi della console](IT-Age-of-Power-Console-Commands)
- [Missioni e NPC](IT-Age-of-Power-Quests)
- [Artigianato — indice](IT-Age-of-Power-Crafting)
- [Catalogo oggetti: risorse, abilità e strumenti](IT-Item-Guide-Age-of-Power)
- [Risorse e metodi di ottenimento](IT-Age-of-Power-Resources)

## Yoko Injection

- [Runtime](IT-Yoko)
- [Yoko IDE](IT-Yoko)
- [Avvio rapido degli script](IT-Yoko)
- [AutoLoad e macro](IT-AutoLoad)
- [Manuale API e Inspector](IT-API-Manual)
- [Runtime API completa](Runtime-API-Manual)
- [Indice alfabetico API](Runtime-API-Alphabetical-Index)
- [Audit Runtime API](Runtime-API-Audit)

## Sviluppo e pubblicazione

- [Architettura](IT-Build-and-Testing)
- [Compilazione dai sorgenti](IT-Build-and-Testing)
- [Test](IT-Build-and-Testing)
- [Risoluzione dei problemi](IT-Troubleshooting)
- [FAQ](IT-Troubleshooting)
- [Sicurezza e regole](IT-Troubleshooting)
- [Ordine di caricamento dei file](IT-Build-and-Testing)
- [Pubblicazione della Wiki](IT-Build-and-Testing)
<!-- LOCALIZED-NAVIGATION:END -->

![ClassicUO Age of Power — Kyiv, guerriero e simboli ucraini](images/wiki-hero-kyiv-warrior.png)

## Wiki dettagliata in italiano

1. [Installazione e aggiornamento](IT-Installation)
2. [Funzioni Bad Newbie](IT-Bad-Newbie)
3. [Panoramica di Age of Power](IT-Age-of-Power)
4. [Comandi console del server](IT-Age-of-Power-Console-Commands)
5. [Missioni](IT-Age-of-Power-Quests)
6. [Artigianato](IT-Age-of-Power-Crafting)
7. [Risorse](IT-Age-of-Power-Resources)
8. [Yoko Runtime e IDE](IT-Yoko)
9. [AutoLoad e macro](IT-AutoLoad)
10. [API Manual e Inspector](IT-API-Manual)
11. [Build e test](IT-Build-and-Testing)
12. [Risoluzione dei problemi](IT-Troubleshooting)

## Informazioni sull’edizione

**ClassicUO — Bad Newbie & Yoko Injection Edition** è una build non ufficiale per Windows x64. Include ClassicUO, le impostazioni Bad Newbie, Yoko Injection Runtime, una finestra IDE separata basata su Eclipse Theia e un API Manual generato dalla registrazione reale del Runtime.

I dati di gioco di Ultima Online non sono inclusi. Il progetto non è un prodotto ufficiale di Electronic Arts, Broadsword, Ultima Online o del team ClassicUO.

## Contenuto del pacchetto

- `client` — client completo pronto all’uso con Yoko;
- `project` — sorgenti dell’edizione completa;
- `client-without-yoko` — client Bad Newbie senza Yoko;
- `project-without-yoko` — sorgenti senza Yoko;
- `open-font-pack` — font facoltativi con licenze aperte;
- `verification` — rapporti di build e test.

## Installazione

1. Estrarre l’archivio della build in una cartella scrivibile.
2. Scegliere `client` oppure `client-without-yoko`.
3. Avviare `ClassicUO.exe`.
4. Selezionare la propria cartella dati di Ultima Online ottenuta legalmente.
5. Configurare server e account.

Confrontare lo SHA-256 dell’archivio con il file `.sha256.txt` adiacente.

## Bad Newbie

Aprire **Options → Bad Newbie**. Sono disponibili:

- distanza di visibilità e linea del territorio;
- aggiramento degli ostacoli con un massimo di cinque tile aggiuntivi;
- indicatori di lancio separati per personaggio proprio, altri giocatori e NPC/mostri;
- lunghezza della barra `0–200` pixel, con `0` che la nasconde;
- font, dimensione e colore indipendenti per interfaccia, journal, chat, overhead, nomi, danni, tooltip, schede hover ed etichette degli incantesimi;
- font `.ttf` e `.otf` nella cartella `Fonts`;
- schede hover per personaggi, oggetti, backpack, contenitori annidati, equipaggiamento e tile;
- Info Bar, AutoLoot, AutoBuy e AutoSell.

Con **Use original game/source color**, il cambio del font mantiene l’hue UO dinamico originale e non rende il testo nero.

Le schede hover mostrano soltanto dati realmente disponibili: nome del server, etichetta locale, serial, graphic/body/tile ID, hue, quantità, coordinate, contenitore, layer e proprietà ricevute. I valori server nascosti non vengono inventati.

## Yoko Runtime

Il punto di ingresso Yoko BASIC è:

```vb
SUB Main()
    UO.Print('Yoko avviato')
END SUB
```

L’intero documento viene indicizzato all’apertura o alla modifica; non è necessario scorrere fino in fondo. È possibile eseguire più script in parallelo con stati indipendenti.

Usare `UO.Wait(...)` nei cicli lunghi per mantenere reattiva l’interfaccia.

## Yoko IDE

L’IDE usa **Eclipse Theia** con Monaco. Comprende Explorer, Editor, Outline, Problems, Output, Debug Console, API Inspector, Variables, Watch, Call Stack e API Manual.

Colori di stato: verde — in esecuzione, giallo — in pausa, nero/colore normale del tema — selezionato e arrestato.

| Azione | Tasto |
| --- | --- |
| Esegui script corrente | `F5` |
| Avvia `SUB Main` senza debug | `Ctrl+F5` |
| Avvia debug | `F4` |
| Valida | `F6` |
| Pausa/riprendi | `F7` |
| Continua | `F8` |
| Breakpoint | `F9` |
| Step Over | `F10` |
| Step Into | `F11` |
| Step Out | `Shift+F11` |
| Arresta | `Shift+F5` |
| Riavvia debug | `Ctrl+Shift+F5` |
| Documentazione del simbolo | `Ctrl+F1` |

I comandi step sono disponibili quando il debugger è fermo su un’istruzione. La riga corrente viene evidenziata.

## AutoLoad e macro

I file AutoLoad si trovano direttamente in `Autoload`; gli script normali in `Autoload\Scripts`. Sono supportati `.sc`, `.inj`, `.bas` e `.txt`.

Scegliere il file attivo in **Options → Yoko Injection**. La scelta viene salvata separatamente per ogni personaggio. Entrando nel gioco viene avviato soltanto `SUB Main()` dell’AutoLoad selezionato.

In **Options → Macros → Classic**:

- **Yoko Auto Load** elenca le procedure dell’AutoLoad scelto e consente di assegnarle a un tasto;
- **Yoko Example** salva uno script completo `SUB Main() ... END SUB` nel normale profilo macro.

Un nuovo file IDE viene salvato in `Autoload\Scripts`; un file aperto torna al proprio percorso originale.

## API Manual

La registrazione Runtime è l’unica fonte attendibile. Il Manual contiene firme reali, parametri, valori predefiniti, ritorno/effetto, valori ammessi, percorso dei dati ed esempi Yoko validi. Le `SUB` e `FUNCTION` utente rimangono in Outline.

Audit API: 0 elementi mancanti o non registrati, 0 firme non valide, 0 duplicati e 0 esempi non validi.

## Risoluzione rapida

- API Manual vuoto: verificare il client completo e non sovrascriverlo con vecchi file IDE.
- `Already running: Main`: arrestare l’istanza attiva prima di riavviare.
- F10/F11 inattivi: avviare Debug e fermarsi su un breakpoint.
- Client bloccato: inserire `UO.Wait(...)` nei cicli.
- Indicatore NPC assente: controllare opzione NPC/Monster, lunghezza, visibilità ed eventi del server.

Prima di usare automazioni, verificare le regole del server. Non pubblicare credenziali, profili privati, log o dati di gioco protetti.

---

<!-- LOCALIZED-NAVIGATION:START -->
**Navigazione:**
- [Guida](Manual-IT)
- [Installazione](IT-Installation)
- [Bad Newbie](IT-Bad-Newbie)
- [Runtime e IDE Yoko](IT-Yoko)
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
