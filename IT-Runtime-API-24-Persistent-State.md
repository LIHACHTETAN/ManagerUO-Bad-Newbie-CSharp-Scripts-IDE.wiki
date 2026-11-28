[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# Runtime API — Stato persistente

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-adddir"></a>
### [UO.AddDir](IT-UO-Topic-movement#uo-adddir)

[Movimento](IT-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-addfigure"></a>
### [UO.AddFigure](IT-UO-Topic-client-ui#uo-addfigure)

[Client UI](IT-UO-Topic-client-ui)

Aggiunge una figura locale alla mappa del mondo ClassicUO e restituisce il suo ID. La figura viene memorizzata sul lato client, il server di gioco non viene informato.


<a id="api-uo-addgate"></a>
### [UO.AddGate](IT-UO-Topic-magic#uo-addgate)

[Magia](IT-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-alarm"></a>
### [UO.Alarm](IT-UO-Topic-sound-visual-environment#uo-alarm)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Stampa la parola Alarm nel syslog locale ClassicUO. Utilizzare come nota sul verificarsi di una condizione nello script.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](IT-UO-Topic-movement#uo-alwaysrun)

[Movimento](IT-UO-Topic-movement)

Legge o modifica l'impostazione di funzionamento costante dell'attuale profilo ClassicUO.


<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](IT-UO-Topic-diagnostics-introspection#uo-apinameexists)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Controlla la registrazione del nome della funzione nativa richiamata.


<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](IT-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Controlla se è registrato un valore di runtime o un oggetto denominato.


<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](IT-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Verifica la registrazione di un nome con il numero di argomenti specificato.


<a id="api-uo-arm"></a>
### [UO.Arm](IT-UO-Topic-character#uo-arm)

[Carattere](IT-UO-Topic-character)

Ripristina un set di armi e scudi con nome precedentemente salvato.


<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](IT-UO-Topic-shops-vendors#uo-autobuy)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Crea, aggiorna o elimina una regola di acquisto automatico nell'elenco predefinito principale dell'attuale profilo BadNewbie. Il comando configura l'elaborazione futura dell'offerta del venditore NPC; non dice compra/vendi, non apre un negozio e non conferma la transazione. Procedura completa: [elenchi dei negozi](IT-Shop-Lists).


<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](IT-UO-Topic-shops-vendors#uo-autobuyex)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Crea, aggiorna o elimina una regola di acquisto automatico nell'elenco predefinito principale dell'attuale profilo BadNewbie. Il comando configura l'elaborazione futura dell'offerta del venditore NPC; non dice compra/vendi, non apre un negozio e non conferma la transazione. Procedura completa: [elenchi dei negozi](IT-Shop-Lists).


<a id="api-uo-autosell"></a>
### [UO.AutoSell](IT-UO-Topic-shops-vendors#uo-autosell)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Crea, aggiorna o elimina una regola di vendita automatica nell'elenco predefinito principale dell'attuale profilo BadNewbie. Il comando configura l'elaborazione futura dell'offerta del venditore NPC; non dice compra/vendi, non apre un negozio e non conferma la transazione. Procedura completa: [elenchi dei negozi](IT-Shop-Lists).


<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](IT-UO-Topic-combat#uo-bandageself)

[Combattimento](IT-UO-Topic-combat)

Posiziona il personaggio come bersaglio UO.Wait e usa una benda di tipo `0x0E21` selezionata dallo zaino. L'operazione viene inviata dal client ed eseguita in modo asincrono dal server.


<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](IT-UO-Topic-books#uo-booksetheader)

[Libri](IT-UO-Topic-books)

Specifica il titolo e l'autore del libro modificabile aperto.


<a id="api-uo-bow"></a>
### [UO.Bow](IT-UO-Topic-speech-chat#uo-bow)

[Parlato e chat](IT-UO-Topic-speech-chat)

Invia l'azione del personaggio dell'arco tramite GameActions.EmoteAction.


<a id="api-uo-buy"></a>
### [UO.Buy](IT-UO-Topic-shops-vendors#uo-buy)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Crea, aggiorna o elimina una regola di acquisto automatico nell'elenco predefinito principale dell'attuale profilo BadNewbie. Il comando configura l'elaborazione futura dell'offerta del venditore NPC; non dice compra/vendi, non apre un negozio e non conferma la transazione. Procedura completa: [elenchi dei negozi](IT-Shop-Lists).


<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](IT-UO-Topic-mobiles#uo-canchangename)

[Personaggi e creature](IT-UO-Topic-mobiles)

Controlla il segno noto del client della capacità di rinominare mobile.


<a id="api-uo-checklag"></a>
### [UO.CheckLag](IT-UO-Topic-client-connection#uo-checklag)

[Cliente e connessione](IT-UO-Topic-client-connection)

Controlla se è stata ricevuta una nuova risposta dal server di gioco entro il tempo assegnato. Utile prima di continuare lo script dopo un ritardo di rete.


<a id="api-uo-checklos"></a>
### [UO.CheckLOS](IT-UO-Topic-world-geometry#uo-checklos)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Verifica la passabilità locale di una linea tra due punti sulla mappa tramite CheckPortableLineOfSight.


<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](IT-UO-Topic-client-ui#uo-circletrans)

[Client UI](IT-UO-Topic-client-ui)

Legge o modifica l'impostazione del cerchio di trasparenza del profilo attivo.


<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](IT-UO-Topic-client-ui#uo-clearfigures)

[Client UI](IT-UO-Topic-client-ui)

Elimina tutte le forme di mappa personalizzate e le relative voci di runtime.


<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](IT-UO-Topic-client-ui#uo-clearinfowindow)

[Client UI](IT-UO-Topic-client-ui)

Cancella le righe della finestra di testo del client.


<a id="api-uo-closeuo"></a>
### [UO.CloseUO](IT-UO-Topic-client-connection#uo-closeuo)

[Cliente e connessione](IT-UO-Topic-client-connection)

Richiede all'applicazione client corrente di uscire tramite Client.Game.Exit.


<a id="api-uo-concolor"></a>
### [UO.ConColor](IT-UO-Topic-client-ui#uo-concolor)

[Client UI](IT-UO-Topic-client-ui)

Imposta UO hue per i successivi messaggi di sistema di questo runtime di script.


<a id="api-uo-connect"></a>
### [UO.Connect](IT-UO-Topic-client-connection#uo-connect)

[Cliente e connessione](IT-UO-Topic-client-connection)

Richiede la connessione o la riconnessione della sessione client corrente.


<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](IT-UO-Topic-menus-context-menus#uo-consoleentryreply)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Risponde con testo al prompt del server attivo tramite MessageManager.SendServerPromptResponse.


<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](IT-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Risponde con testo al prompt del server attivo tramite MessageManager.SendServerPromptResponse.


<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](IT-UO-Topic-world-geometry#uo-convertintegertoflags)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Analizza una maschera numerica di flag di riquadro in un array di nomi di enumerazione TileFlag.


<a id="api-uo-disarm"></a>
### [UO.Disarm](IT-UO-Topic-character#uo-disarm)

[Carattere](IT-UO-Topic-character)

Rimuove armi e scudi dalle mani: livelli 1 e 2. Non influisce sugli indumenti.


<a id="api-uo-disconnect"></a>
### [UO.Disconnect](IT-UO-Topic-client-connection#uo-disconnect)

[Cliente e connessione](IT-UO-Topic-client-connection)

Disconnette il trasporto client corrente o installato e prepara gli script per la riconnessione.


<a id="api-uo-dismount"></a>
### [UO.Dismount](IT-UO-Topic-character#uo-dismount)

[Carattere](IT-UO-Topic-character)

Scendi da cavallo e metti una "sella" nello zaino: un oggetto associato al cavallo, vedi.

<a id="api-uo-dist"></a>
### [UO.Dist](IT-UO-Topic-world-geometry#uo-dist)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Calcola la distanza in celle tra due punti del mondo: la maggiore delle differenze assolute tra X e Y.


<a id="api-uo-drag"></a>
### [UO.Drag](IT-UO-Topic-items#uo-drag)

[Oggetti](IT-UO-Topic-items)

Solleva un elemento specifico sul cursore; un modulo separato a quattro argomenti trascina il mouse in una finestra di Windows.


<a id="api-uo-dump"></a>
### [UO.Dump](IT-UO-Topic-diagnostics-introspection#uo-dump)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Stampa un'istantanea diagnostica di un oggetto noto al client.


<a id="api-uo-dye"></a>
### [UO.Dye](IT-UO-Topic-items#uo-dye)

[Oggetti](IT-UO-Topic-items)

Utilizza l'oggetto colorante trasferito; il secondo argomento preimposta l'oggetto UO.Wait-target.


<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](IT-UO-Topic-speech-chat#uo-emoteaction)

[Parlato e chat](IT-UO-Topic-speech-chat)

Invia il nome della stringa di azione/animazione del carattere a GameActions.EmoteAction.


<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](IT-UO-Topic-conversion-compatibility#uo-euo2id)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Decodifica la notazione letterale EasyUO in radice 26 con A=0.


<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](IT-UO-Topic-conversion-compatibility#uo-euo2inj)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Decodifica la notazione letterale EasyUO in radice 26 con A=0.


<a id="api-uo-exists"></a>
### [UO.Exists](IT-UO-Topic-items#uo-exists)

[Oggetti](IT-UO-Topic-items)

Verifica la presenza di un oggetto non eliminato nel mondo locale del client.


<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](IT-UO-Topic-diagnostics-introspection#uo-extendedinfo)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Restituisce quattro campi della configurazione della connessione client corrente.


<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](IT-UO-Topic-client-ui#uo-fillinfowindow)

[Client UI](IT-UO-Topic-client-ui)

Aggiunge una riga a una finestra di testo e la visualizza.


<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](IT-UO-Topic-client-ui#uo-fillnewwindow)

[Client UI](IT-UO-Topic-client-ui)

Cancella la finestra di testo, aggiunge una riga e la mostra.


<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](IT-UO-Topic-speech-chat#uo-filterspeech)

[Parlato e chat](IT-UO-Topic-speech-chat)

Abilita o disabilita il filtro vocale del client.


<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](IT-UO-Topic-sound-visual-environment#uo-filterweather)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Abilita o disabilita il filtro meteo del client.


<a id="api-uo-flying"></a>
### [UO.Flying](IT-UO-Topic-character#uo-flying)

[Carattere](IT-UO-Topic-character)

Controlla se il personaggio sta attualmente volando. Questo di solito è necessario per Gargoyle: ad esempio prima di iniziare una rotta o prima di richiedere l'abilitazione di un volo. Risponde alla domanda "il mio personaggio sta volando adesso?" senza discussione. Il comando legge solo lo stato: non abilita il volo, l'atterraggio o il movimento del personaggio.


<a id="api-uo-fontcolor"></a>
### [UO.FontColor](IT-UO-Topic-client-ui#uo-fontcolor)

[Client UI](IT-UO-Topic-client-ui)

Imposta hue sul successivo UO.UOAMessage locale di questo script. Non cambia il colore del discorso del personaggio, il normale tema UO.Print, InfoFindList o IDE.


<a id="api-uo-forget"></a>
### [UO.Forget](IT-UO-Topic-items#uo-forget)

[Oggetti](IT-UO-Topic-items)

Senza messaggio, rimuove il nome memorizzato dagli oggetti runtime.


<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](IT-UO-Topic-journal#uo-foundedparamid)

[Journal](IT-UO-Topic-journal)

Restituisce il numero dell'alternativa del modello di ricerca corrispondente.


<a id="api-uo-frozen"></a>
### [UO.Frozen](IT-UO-Topic-character#uo-frozen)

[Carattere](IT-UO-Topic-character)

Controlla il flag di paralisi del personaggio noto al client.


<a id="api-uo-funrunning"></a>
### [UO.FunRunning](IT-UO-Topic-scripts-runtime#uo-funrunning)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Controlla se viene eseguita la richiamata C# registrata con il nome specificato. Risultato 1 abilita la pausa manuale; un'attività completata o annullata dà 0.


<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](IT-UO-Topic-client-connection#uo-gameserveripstring)

[Cliente e connessione](IT-UO-Topic-client-connection)

Legge l'indirizzo del server configurato dalle impostazioni globali del client.


<a id="api-uo-getaltname"></a>
### [UO.GetAltName](IT-UO-Topic-items#uo-getaltname)

[Oggetti](IT-UO-Topic-items)

Legge il titolo del personaggio noto al cliente: ad esempio professione o firma dopo il nome.


<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](IT-UO-Topic-shops-vendors#uo-getautobuydelay)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Legge l'attuale ritardo di acquisto automatico dal profilo cliente.


<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](IT-UO-Topic-shops-vendors#uo-getautoselldelay)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Legge l'attuale ritardo della vendita automatica dal profilo cliente.


<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](IT-UO-Topic-buffs-effects#uo-getbuffbarinfo)

[Potenziamenti ed effetti](IT-UO-Topic-buffs-effects)

Restituisce un'istantanea delle icone dei buff del personaggio corrente.


<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](IT-UO-Topic-localization#uo-getcliloc)

[Localizzazione](IT-UO-Topic-localization)

Legge il testo delle proprietà dell'oggetto finito da OPL. GetTooltip e GetCliloc sono sinonimi.


<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](IT-UO-Topic-localization#uo-getclilocbyid)

[Localizzazione](IT-UO-Topic-localization)

Traduce il modello clicoc dai file di gioco e sostituisce i parametri passati.


<a id="api-uo-getcolor"></a>
### [UO.GetColor](IT-UO-Topic-items#uo-getcolor)

[Oggetti](IT-UO-Topic-items)

Legge l'oggetto hue e lo formatta come una stringa esadecimale.


<a id="api-uo-getcontent"></a>
### [UO.GetContent](IT-UO-Topic-containers#uo-getcontent)

[Contenitori](IT-UO-Topic-containers)

Legge il contenuto diretto di un contenitore o di oggetti caricati a terra.


<a id="api-uo-getdex"></a>
### [UO.GetDex](IT-UO-Topic-character#uo-getdex)

[Carattere](IT-UO-Topic-character)

Legge l'agilità attuale (Dexterity, DEX) del personaggio.


<a id="api-uo-getdir"></a>
### [UO.GetDir](IT-UO-Topic-movement#uo-getdir)

[Movimento](IT-UO-Topic-movement)

Legge la direzione del carattere dal modello client.


<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](IT-UO-Topic-profiles-configuration#uo-geteasyuo)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Legge una stringa dal registro Windows dell'utente EasyUO.


<a id="api-uo-getflags"></a>
### [UO.GetFlags](IT-UO-Topic-items#uo-getflags)

[Oggetti](IT-UO-Topic-items)

Legge la maschera di bit Entity.Flags da un oggetto noto locale.


<a id="api-uo-getflying"></a>
### [UO.GetFlying](IT-UO-Topic-character-Part-2#uo-getflying)

[Carattere](IT-UO-Topic-character)

Controlla se il personaggio sta attualmente volando. Questo di solito è necessario per Gargoyle: ad esempio prima di iniziare una rotta o prima di richiedere l'abilitazione di un volo. Risponde alla domanda "il mio personaggio sta volando adesso?" senza discussione. Il comando legge solo lo stato: non abilita il volo, l'atterraggio o il movimento del personaggio.


<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](IT-UO-Topic-character-Part-2#uo-getfrozen)

[Carattere](IT-UO-Topic-character)

Controlla il flag di paralisi del personaggio noto al client.


<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](IT-UO-Topic-items#uo-getgraphic)

[Oggetti](IT-UO-Topic-items)

Legge graphic di un elemento o body di un carattere e lo restituisce in testo esadecimale.


<a id="api-uo-getinfo"></a>
### [UO.GetInfo](IT-UO-Topic-diagnostics-introspection#uo-getinfo)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Restituisce il nome del carattere solo per il selettore di caratteri esatto.


<a id="api-uo-getint"></a>
### [UO.GetInt](IT-UO-Topic-character-Part-2#uo-getint)

[Carattere](IT-UO-Topic-character)

Legge l'intelligenza attuale (Intelligence, INT) del personaggio.


<a id="api-uo-getlocked"></a>
### [UO.GetLocked](IT-UO-Topic-items#uo-getlocked)

[Oggetti](IT-UO-Topic-items)

Controlla la paralisi mobile.


<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](IT-UO-Topic-world-geometry#uo-getmapcell)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Legge graphic, bandiere di altezza e terra in un quadrato della mappa.


<a id="api-uo-getmobile"></a>
### [UO.GetMobile](IT-UO-Topic-mobiles#uo-getmobile)

[Personaggi e creature](IT-UO-Topic-mobiles)

Raccoglie un record compatto di proprietà una per una ID.


<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](IT-UO-Topic-mobiles#uo-getmobiles)

[Personaggi e creature](IT-UO-Topic-mobiles)

Ottiene un array ID di caratteri caricati corrispondenti/NPC. È necessario quando lo script deve controllare diversi target, selezionarne uno proprio, calcolare l'ambiente o aggiungere la propria condizione prima di un'azione.


<a id="api-uo-getname"></a>
### [UO.GetName](IT-UO-Topic-items#uo-getname)

[Oggetti](IT-UO-Topic-items)

Legge il nome di un oggetto o di un personaggio noto al client.


<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](IT-UO-Topic-character-Part-2#uo-getparalisa)

[Carattere](IT-UO-Topic-character)

Controlla il flag di paralisi del personaggio noto al client.


<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](IT-UO-Topic-character-Part-2#uo-getparalysed)

[Carattere](IT-UO-Topic-character)

Controlla il flag di paralisi del personaggio noto al client.


<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](IT-UO-Topic-character-Part-2#uo-getparalyzed)

[Carattere](IT-UO-Topic-character)

Controlla il flag di paralisi del personaggio noto al client.


<a id="api-uo-getparent"></a>
### [UO.GetParent](IT-UO-Topic-containers#uo-getparent)

[Contenitori](IT-UO-Topic-containers)

Legge il genitore immediato dell'elemento.


<a id="api-uo-getprice"></a>
### [UO.GetPrice](IT-UO-Topic-shops-vendors#uo-getprice)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Legge l'Item.Price noto al client per l'articolo serial.


<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](IT-UO-Topic-items#uo-getquantity)

[Oggetti](IT-UO-Topic-items)

Legge il numero di unità in una pila di articoli.


<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](IT-UO-Topic-quests-virtues#uo-getquestarrow)

[Missioni e virtù](IT-UO-Topic-quests-virtues)

Legge la posizione della freccia dell'attività del server. Consente allo script di sapere dove punta la freccia ricevuta dal server; non legge il comando Track.


<a id="api-uo-getresist"></a>
### [UO.GetResist](IT-UO-Topic-character-Part-2#uo-getresist)

[Carattere](IT-UO-Topic-character)

Legge una delle resistenze del tuo personaggio utilizzando un selettore numerico o di stringa.


<a id="api-uo-getrun"></a>
### [UO.GetRun](IT-UO-Topic-movement#uo-getrun)

[Movimento](IT-UO-Topic-movement)

Controlla la bandiera in esecuzione nell'ultima direzione nota mobile.


<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](IT-UO-Topic-character-Part-3#uo-getstatlockstate)

[Carattere](IT-UO-Topic-character)

Legge la modalità di modifica delle caratteristiche locali.


<a id="api-uo-getstr"></a>
### [UO.GetStr](IT-UO-Topic-character-Part-3#uo-getstr)

[Carattere](IT-UO-Topic-character)

Legge la potenza attuale (Strength, Str) del carattere.


<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](IT-UO-Topic-world-geometry#uo-getsurfacez)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Legge l'altezza media della superficie del terreno in una cella.


<a id="api-uo-gettitle"></a>
### [UO.GetTitle](IT-UO-Topic-character-Part-3#uo-gettitle)

[Carattere](IT-UO-Topic-character)

Legge il titolo del personaggio noto al cliente: ad esempio professione o firma dopo il nome.


<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](IT-UO-Topic-items#uo-gettooltip)

[Oggetti](IT-UO-Topic-items)

Legge il testo delle proprietà dell'oggetto finito da OPL. GetTooltip e GetCliloc sono sinonimi.


<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](IT-UO-Topic-items#uo-gettooltiprec)

[Oggetti](IT-UO-Topic-items)

Legge le proprietà strutturate: cliloc ID e i parametri di ciascuna voce OPL.


<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](IT-UO-Topic-localization#uo-getusercodepage)

[Localizzazione](IT-UO-Topic-localization)

Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo.


<a id="api-uo-getword"></a>
### [UO.GetWord](IT-UO-Topic-files-json-data#uo-getword)

[File / JSON / Dati](IT-UO-Topic-files-json-data)

Ottiene una singola parola o campo dal testo. Utile per analizzare coordinate, un elenco di priorità o impostazioni di script salvate.


<a id="api-uo-ground"></a>
### [UO.Ground](IT-UO-Topic-containers#uo-ground)

[Contenitori](IT-UO-Topic-containers)

Restituisce un designatore di terreno speciale per il parametro del contenitore di ricerca o la destinazione del trasferimento.


<a id="api-uo-help"></a>
### [UO.Help](IT-UO-Topic-diagnostics-introspection#uo-help)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](IT-UO-Topic-client-ui#uo-helprequest)

[Client UI](IT-UO-Topic-client-ui)

Richiede il menu di aiuto del server.


<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](IT-UO-Topic-conversion-compatibility#uo-hex2int)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Converte un valore numerico o un testo numerico in un int.


<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](IT-UO-Topic-http#uo-http_body)

[HTTP](IT-UO-Topic-http)

Legge il testo dell'ultima risposta HTTP di questo script. Ad esempio, dopo HTTP_Get puoi analizzare JSON con le impostazioni o confrontare la risposta del tuo servizio con la stringa prevista. La lettura stessa non va in rete.


<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](IT-UO-Topic-http#uo-http_get)

[HTTP](IT-UO-Topic-http)

Carica i dati su HTTP/HTTPS. Adatto per leggere le impostazioni del tuo servizio o ricevere un file; non gestisce la connessione del gioco né esegue il codice scaricato.


<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](IT-UO-Topic-http#uo-http_header)

[HTTP](IT-UO-Topic-http)

Legge le intestazioni dell'ultima risposta HTTP di questo script: ad esempio Content-Type, per scoprire il formato dati dichiarato. Questo non è il corpo della risposta, le intestazioni della richiesta o il codice numerico HTTP.


<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](IT-UO-Topic-http#uo-http_post)

[HTTP](IT-UO-Topic-http)

Invia un testo al suo servizio HTTP utilizzando il metodo POST e restituisce il testo di risposta. Ad esempio, uno script può segnalare una fermata del percorso. Questo non è un comando Telegram/Discord già pronto: il loro protocollo, l'autorizzazione e il formato della richiesta richiedono un supporto separato.


<a id="api-uo-info"></a>
### [UO.Info](IT-UO-Topic-diagnostics-introspection#uo-info)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Senza argomento, consente al targeting locale di selezionare un oggetto o un personaggio caricato. Dopo la selezione, si apre la finestra Informazioni oggetto C# e vengono visualizzate le informazioni nel registro. Il modulo Info(serial) visualizza immediatamente il testo sull'oggetto specificato nel registro e non apre l'ispettore. Se la selezione interattiva non è disponibile, il modulo senza argomento utilizza lasttarget. Per le tessere terrestri e statiche utilizzare InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](IT-UO-Topic-diagnostics-introspection#uo-infocolor)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Registra il colore dell'oggetto in formato esadecimale 0xHHHH. Senza argomenti, viene utilizzato lasttarget; non esiste alcun valore di ritorno.

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](IT-UO-Topic-conversion-compatibility#uo-inj2euo)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Codifica il numero di bit 32 serial con le lettere A..Z per EasyUO.


<a id="api-uo-inparty"></a>
### [UO.InParty](IT-UO-Topic-party#uo-inparty)

[Gruppo](IT-UO-Topic-party)

Verifica la presenza di un gruppo corrente in base allo stato Party del client.


<a id="api-uo-int"></a>
### [UO.Int](IT-UO-Topic-character-Part-3#uo-int)

[Carattere](IT-UO-Topic-character)

Legge l'intelligenza attuale (Intelligence, INT) del personaggio.


<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](IT-UO-Topic-conversion-compatibility#uo-int2hex)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Formatta int come una stringa esadecimale serial.


<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](IT-UO-Topic-party#uo-invitetoparty)

[Gruppo](IT-UO-Topic-party)

Richiede un invito per un personaggio a unirsi al gruppo.


<a id="api-uo-isfemale"></a>
### [UO.IsFemale](IT-UO-Topic-character-Part-3#uo-isfemale)

[Carattere](IT-UO-Topic-character)

Controlla il segno del genere femminile mobile.


<a id="api-uo-isflying"></a>
### [UO.IsFlying](IT-UO-Topic-character-Part-3#uo-isflying)

[Carattere](IT-UO-Topic-character)

Controlla se il personaggio sta attualmente volando. Questo di solito è necessario per Gargoyle: ad esempio prima di iniziare una rotta o prima di richiedere l'abilitazione di un volo. Risponde alla domanda "il mio personaggio sta volando adesso?" senza discussione. Il comando legge solo lo stato: non abilita il volo, l'atterraggio o il movimento del personaggio.


<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](IT-UO-Topic-character-Part-3#uo-isfrozen)

[Carattere](IT-UO-Topic-character)

Controlla il flag di paralisi del personaggio noto al client.


<a id="api-uo-ishouse"></a>
### [UO.IsHouse](IT-UO-Topic-multis-houses#uo-ishouse)

[Multi e case](IT-UO-Topic-multis-houses)

Controlla il multi flag per un oggetto caricato: una casa, una nave o un'altra struttura multi-tile.


<a id="api-uo-ismovable"></a>
### [UO.IsMovable](IT-UO-Topic-items#uo-ismovable)

[Oggetti](IT-UO-Topic-items)

Controlla i segni locali di portabilità di un oggetto noto utilizzando le regole di selezione Classic UO.


<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](IT-UO-Topic-character-Part-3#uo-isparalysed)

[Carattere](IT-UO-Topic-character)

Controlla il flag di paralisi del personaggio noto al client.


<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](IT-UO-Topic-character-Part-3#uo-isparalyzed)

[Carattere](IT-UO-Topic-character)

Controlla il flag di paralisi del personaggio noto al client.


<a id="api-uo-isrunning"></a>
### [UO.IsRunning](IT-UO-Topic-movement#uo-isrunning)

[Movimento](IT-UO-Topic-movement)

Controlla la bandiera in esecuzione nell'ultima direzione nota mobile.


<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](IT-UO-Topic-character-Part-3#uo-isyellowhits)

[Carattere](IT-UO-Topic-character)

Controlla il flag giallo della barra della salute mobile.


<a id="api-uo-keypress"></a>
### [UO.KeyPress](IT-UO-Topic-mouse-keyboard#uo-keypress)

[Mouse e tastiera](IT-UO-Topic-mouse-keyboard)

Sintetizza una o più pressioni di tasti virtuali.


<a id="api-uo-launch"></a>
### [UO.Launch](IT-UO-Topic-scripts-runtime#uo-launch)

[Script e runtime](IT-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-light"></a>
### [UO.Light](IT-UO-Topic-sound-visual-environment#uo-light)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Imposta localmente l'illuminazione generale del client.


<a id="api-uo-lineid"></a>
### [UO.LineID](IT-UO-Topic-journal#uo-lineid)

[Journal](IT-UO-Topic-journal)

Restituisce il numero serial dell'autore della registrazione a giornale selezionata.


<a id="api-uo-lineindex"></a>
### [UO.LineIndex](IT-UO-Topic-journal#uo-lineindex)

[Journal](IT-UO-Topic-journal)

Restituisce l'indice corrente della voce selezionata, se è ancora memorizzato nel registro.


<a id="api-uo-linename"></a>
### [UO.LineName](IT-UO-Topic-journal#uo-linename)

[Journal](IT-UO-Topic-journal)

Restituisce il nome dell'autore della voce di diario selezionata.


<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](IT-UO-Topic-world-geometry-Part-2#uo-losoptions)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Legge o salva la maschera dei parametri locali LOS runtime.


<a id="api-uo-mfgi"></a>
### [UO.MFGI](IT-UO-Topic-search-Part-2#uo-mfgi)

[Cerca](IT-UO-Topic-search)

Stampa l'elenco corrente dei risultati della ricerca.


<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](IT-UO-Topic-mobiles#uo-mobilecanberenamed)

[Personaggi e creature](IT-UO-Topic-mobiles)

Controlla il segno noto del client della capacità di rinominare mobile.


<a id="api-uo-morph"></a>
### [UO.Morph](IT-UO-Topic-client-ui#uo-morph)

[Client UI](IT-UO-Topic-client-ui)

Cambia localmente il graphic del personaggio corrente.


<a id="api-uo-msg"></a>
### [UO.Msg](IT-UO-Topic-speech-chat#uo-msg)

[Parlato e chat](IT-UO-Topic-speech-chat)

Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.


<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](IT-UO-Topic-movement-Part-2#uo-opendoor)

[Movimento](IT-UO-Topic-movement)

Richiede che la porta venga aperta per il personaggio.


<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](IT-UO-Topic-character-Part-4#uo-paralyzed)

[Carattere](IT-UO-Topic-character)

Controlla il flag di paralisi del personaggio noto al client.


<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](IT-UO-Topic-party#uo-partyacceptinvite)

[Gruppo](IT-UO-Topic-party)

Accetta l'invito salvato al gruppo.


<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](IT-UO-Topic-party#uo-partycanlootme)

[Gruppo](IT-UO-Topic-party)

Cambia se i membri del gruppo possono rimuovere oggetti da un cadavere.


<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](IT-UO-Topic-party#uo-partydeclineinvite)

[Gruppo](IT-UO-Topic-party)

Rifiuta un invito di gruppo salvato.


<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](IT-UO-Topic-party#uo-partyleave)

[Gruppo](IT-UO-Topic-party)

Richiede al personaggio corrente di lasciare il gruppo.


<a id="api-uo-picking"></a>
### [UO.Picking](IT-UO-Topic-items-Part-2#uo-picking)

[Oggetti](IT-UO-Topic-items)

Controlla se il cursore del client è occupato da un oggetto prelevato.


<a id="api-uo-playwav"></a>
### [UO.PlayWav](IT-UO-Topic-sound-visual-environment#uo-playwav)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Riproduce un file audio locale.


<a id="api-uo-predictedx"></a>
### [UO.PredictedX](IT-UO-Topic-movement-Part-2#uo-predictedx)

[Movimento](IT-UO-Topic-movement)

Legge la coordinata X prevista dopo i passi già in coda del personaggio.


<a id="api-uo-predictedy"></a>
### [UO.PredictedY](IT-UO-Topic-movement-Part-2#uo-predictedy)

[Movimento](IT-UO-Topic-movement)

Legge la coordinata Y prevista dopo i passi già in coda del personaggio.


<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](IT-UO-Topic-movement-Part-2#uo-predictedz)

[Movimento](IT-UO-Topic-movement)

Legge l'altezza Z prevista dopo i passi già in coda del personaggio.


<a id="api-uo-press"></a>
### [UO.Press](IT-UO-Topic-mouse-keyboard#uo-press)

[Mouse e tastiera](IT-UO-Topic-mouse-keyboard)

Sintetizza una o più pressioni di tasti virtuali.


<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](IT-UO-Topic-proxy#uo-proxyip)

[Proxy](IT-UO-Topic-proxy)

Legge l'indirizzo proxy del profilo corrente per verificare il percorso selezionato prima di connettersi.


<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](IT-UO-Topic-proxy#uo-proxyport)

[Proxy](IT-UO-Topic-proxy)

Legge la porta proxy del profilo corrente per verificare la coppia indirizzo/porta.


<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](IT-UO-Topic-quests-virtues#uo-questrequest)

[Missioni e virtù](IT-UO-Topic-quests-virtues)

Richiede il menu delle attività del server.


<a id="api-uo-random"></a>
### [UO.Random](IT-UO-Topic-files-json-data#uo-random)

[File / JSON / Dati](IT-UO-Topic-files-json-data)

Restituisce un numero intero casuale. Il nuovo modulo UO.Random(min, max) seleziona il numero DAL min AL max compreso. Viene mantenuta la forma precedente UO.Random(max): seleziona da 0 a max−1. Il risultato può essere memorizzato in una variabile e utilizzato come ritardo, coordinata, indice o condizione.


<a id="api-uo-rename"></a>
### [UO.Rename](IT-UO-Topic-mobiles#uo-rename)

[Personaggi e creature](IT-UO-Topic-mobiles)

Richiede la modifica del nome del personaggio/animale domestico.


<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](IT-UO-Topic-mobiles#uo-renamemobile)

[Personaggi e creature](IT-UO-Topic-mobiles)

Richiede la modifica del nome del personaggio/animale domestico.


<a id="api-uo-requeststats"></a>
### [UO.RequestStats](IT-UO-Topic-character-Part-4#uo-requeststats)

[Carattere](IT-UO-Topic-character)

Richiede lo stato del personaggio tramite serial.


<a id="api-uo-resend"></a>
### [UO.Resend](IT-UO-Topic-client-connection#uo-resend)

[Cliente e connessione](IT-UO-Topic-client-connection)

Invia una richiesta per risincronizzare il mondo.


<a id="api-uo-salute"></a>
### [UO.Salute](IT-UO-Topic-speech-chat#uo-salute)

[Parlato e chat](IT-UO-Topic-speech-chat)

Richiede un'animazione di saluto.


<a id="api-uo-scanint"></a>
### [UO.ScanInt](IT-UO-Topic-conversion-compatibility#uo-scanint)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Trova il primo numero con segno double/hex nella stringa, a partire dalla posizione.


<a id="api-uo-set"></a>
### [UO.Set](IT-UO-Topic-profiles-configuration#uo-set)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Modifica una delle tre impostazioni legacy.


<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](IT-UO-Topic-character-Part-4#uo-setarextparams)

[Carattere](IT-UO-Topic-character)

Specifica un server dall'elenco di frammenti e un carattere per l'accesso successivo. Utile quando lo script deve essere ricollegato da un certo personaggio dello stesso account.


<a id="api-uo-setarm"></a>
### [UO.SetArm](IT-UO-Topic-character-Part-4#uo-setarm)

[Carattere](IT-UO-Topic-character)

Ricorda l'arma e lo scudo attuali in un set con nome.


<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](IT-UO-Topic-shops-vendors#uo-setautobuydelay)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Imposta il ritardo di acquisto automatico e salva il profilo corrente.


<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](IT-UO-Topic-shops-vendors#uo-setautoselldelay)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Imposta il ritardo della vendita automatica e salva il profilo corrente.


<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](IT-UO-Topic-search-Part-2#uo-setbadlocation)

[Cerca](IT-UO-Topic-search)

Aggiunge X/Y all'elenco delle celle proibite per i seguenti percorsi MoveXY, MoveXYZ e richiede GetPathArray/GetPathArray3D.


<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](IT-UO-Topic-containers#uo-setcatchbag)

[Contenitori](IT-UO-Topic-containers)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-setdefault"></a>
### [UO.SetDefault](IT-UO-Topic-profiles-configuration#uo-setdefault)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Salva l'alias denominato serial nello stato di runtime.


<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](IT-UO-Topic-profiles-configuration#uo-seteasyuo)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Scrive un valore stringa nel registro di Windows EasyUO.


<a id="api-uo-setevent"></a>
### [UO.SetEvent](IT-UO-Topic-scripts-runtime#uo-setevent)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Abilita o disabilita il monitoraggio dei cambiamenti nello stato del personaggio e ti consente di selezionare una reazione una tantum o ripetuta. Ad esempio, puoi annullare il bersaglio rimanente una volta dopo la morte o ricevere avvisi sulla resistenza bassa. Il gestore è specificato separatamente dalla condizione; lo script principale dovrebbe continuare ad essere eseguito UO.Wait.


<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](IT-UO-Topic-scripts-runtime#uo-seteventproc)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Designa una procedura che il client eseguirà quando uno stato osservato cambia: ad esempio, quando si perde la salute, il mana cambia o appare un nuovo mobile. Permette di separare la reazione dal ciclo principale. La registrazione in sé non esegue nulla: lo script principale deve rimanere attivo; I punti di controllo C#, WaitAsync e UO.Wait gestiscono gli eventi.


<a id="api-uo-setrec"></a>
### [UO.SetRec](IT-UO-Topic-record-playback#uo-setrec)

[Registra/Riproduci](IT-UO-Topic-record-playback)

Prepara la registrazione del prossimo comando legacy UO.


<a id="api-uo-setseason"></a>
### [UO.SetSeason](IT-UO-Topic-sound-visual-environment#uo-setseason)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Cambia localmente la stagione visualizzata.


<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](IT-UO-Topic-client-ui#uo-setshowz)

[Client UI](IT-UO-Topic-client-ui)

Cambia il flag locale showZ runtime.


<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](IT-UO-Topic-client-ui#uo-setsilentmode)

[Client UI](IT-UO-Topic-client-ui)

Cambia il flag locale SilentMode runtime.


<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](IT-UO-Topic-character-Part-4#uo-setstatlockstate)

[Carattere](IT-UO-Topic-character)

Richiede una modifica alla modalità caratteristica.


<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](IT-UO-Topic-character-Part-4#uo-setstatstate)

[Carattere](IT-UO-Topic-character)

Richiede una modifica alla modalità caratteristica.


<a id="api-uo-shardname"></a>
### [UO.ShardName](IT-UO-Topic-client-connection#uo-shardname)

[Cliente e connessione](IT-UO-Topic-client-connection)

Legge il nome del frammento.


<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](IT-UO-Topic-conversion-compatibility#uo-shutdownwindows)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Rifiuta sempre un tentativo di arresto di Windows da uno script.


<a id="api-uo-snap"></a>
### [UO.Snap](IT-UO-Topic-client-ui#uo-snap)

[Client UI](IT-UO-Topic-client-ui)

Salva un'istantanea della finestra grafica del client.


<a id="api-uo-snoop"></a>
### [UO.Snoop](IT-UO-Topic-skills#uo-snoop)

[Abilità](IT-UO-Topic-skills)

Utilizza un contenitore/oggetto, in genere richiedendone l'apertura.


<a id="api-uo-sound"></a>
### [UO.Sound](IT-UO-Topic-sound-visual-environment#uo-sound)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Riproduce l'audio su ID dalle risorse client.


<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](IT-UO-Topic-skills#uo-stealthcnt)

[Abilità](IT-UO-Topic-skills)

Legge il contatore dello spostamento furtivo locale del personaggio.


<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](IT-UO-Topic-diagnostics-introspection#uo-clientinfo)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Legge brevi informazioni sul client in esecuzione.


<a id="api-uo-Convert.ToString"></a>
### UO.Str

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](IT-UO-Topic-sound-visual-environment#uo-ticksanim)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Legge il contrassegno salvato TicksAnim.


<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](IT-UO-Topic-items-Part-2#uo-ticksuse)

[Oggetti](IT-UO-Topic-items)

Legge il contrassegno salvato TicksUse.


<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](IT-UO-Topic-character-Part-4#uo-togglefly)

[Carattere](IT-UO-Topic-character)

Richiede di cambiare il volo del proprio Gargoyle: da terra a volo, da volo a terra. Questa è un'azione e UO.Flying() controlla solo lo stato. Il comando sarà utile prima di un percorso che richiede una determinata modalità.


<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](IT-UO-Topic-character-Part-5#uo-unsetarm)

[Carattere](IT-UO-Topic-character)

Rimuove una voce per un set di armi con nome senza disarmare il personaggio.


<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](IT-UO-Topic-containers#uo-unsetcatchbag)

[Contenitori](IT-UO-Topic-containers)

Cancella il contenitore di ricezione per Grab.


<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](IT-UO-Topic-items-Part-2#uo-usefromground)

[Oggetti](IT-UO-Topic-items)

Cerca un oggetto del graphic dato sul terreno/nel mondo e richiama immediatamente la sua applicazione. Solitamente utilizzato per oggetti vicini, come l'apertura di uno zaino. Una caratteristica importante di questo runtime: la ricerca è basata su FindType e può trovare anche mobile con lo stesso body; Questa non è strettamente una selezione di soli articoli. Per gli elementi con un raggio esplicito e una selezione più vicina, utilizzare UseType(..., ground, ...).


<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](IT-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

[Carattere](IT-UO-Topic-character)

Utilizza il serial specificato tramite bridge.UseObject, solitamente aprendo la bambola di carta del personaggio.


<a id="api-uo-useproxy"></a>
### [UO.UseProxy](IT-UO-Topic-proxy#uo-useproxy)

[Proxy](IT-UO-Topic-proxy)

Controlla se questa sessione è configurata per la connessione tramite un proxy.


<a id="api-uo-userec"></a>
### [UO.UseRec](IT-UO-Topic-record-playback#uo-userec)

[Registra/Riproduci](IT-UO-Topic-record-playback)

Ripete il comando legacy salvato UO.


<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](IT-UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

[Carattere](IT-UO-Topic-character)

Utilizza il personaggio corrente, solitamente aprendo una bambola di carta.


<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](IT-UO-Topic-quests-virtues#uo-usevirtue)

[Missioni e virtù](IT-UO-Topic-quests-virtues)

Richiede l'applicazione della virtù.


<a id="api-uo-version"></a>
### [UO.Version](IT-UO-Topic-diagnostics-introspection#uo-version)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Stampa il nome e la versione runtime del prodotto.
<!-- EXECUTION-OWNERSHIP -->

## Stato di esecuzione e impostazioni di gioco

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

La casella grafica C# IDE controlla l’editor, non l’esecuzione del motore. L’autorizzazione esplicita del modulo di sessione in Manager è un controllo separato.

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings)
