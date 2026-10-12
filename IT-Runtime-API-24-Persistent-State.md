[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# Runtime API — Stato persistente

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-adddir"></a>
### [UO.AddDir](IT-UO-Topic-movement#uo-adddir)

[Movimento](IT-UO-Topic-movement)

Aggiunge i valori passati all'elenco di compatibilità con lo stesso nome per il runtime corrente. Gli elementi vengono serializzati tramite |; Questa è una modifica alla lista locale, non un'azione di gioco indipendente.

<a id="api-uo-addfigure"></a>
### [UO.AddFigure](IT-UO-Topic-client-ui#uo-addfigure)

[Client UI](IT-UO-Topic-client-ui)

Creates a persistent client-side overlay entry used by the actual ClassicUO `WorldMapGump`. The map renders line, ellipse, rectangle, direction-arrow and text figure kinds. World-coordinate figures follow the current map transform/zoom; screen-coordinate figures are relative to the map gump. The returned ID is used by `UpdateFigure` and `RemoveFigure`.

<a id="api-uo-addgate"></a>
### [UO.AddGate](IT-UO-Topic-magic#uo-addgate)

[Magia](IT-UO-Topic-magic)

Il comando viene utilizzato per aggiungere un addebito al runbook dell'oggetto standard.

<a id="api-uo-alarm"></a>
### [UO.Alarm](IT-UO-Topic-sound-visual-environment#uo-alarm)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Stampa la parola Alarm nel syslog locale ClassicUO. Utilizzare come nota sul verificarsi di una condizione nello script.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](IT-UO-Topic-movement#uo-alwaysrun)

[Movimento](IT-UO-Topic-movement)

Modifica lo stato della casella di controllo nelle opzioni client Esegui sempre (se il client supporta questa opzione).

<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](IT-UO-Topic-diagnostics-introspection#uo-apinameexists)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Restituisce 1 se il nome del comando specificato è registrato in fase di esecuzione, 0 altrimenti. Per verificare il numero di argomenti utilizzare ApiSignatureExists, per valori senza chiamata utilizzare ApiParameterExists.

<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](IT-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Controlla un valore di runtime registrato o un oggetto denominato. Restituisce 1 o 0. Un nome vuoto dà 0; le opzioni con UO sono selezionate. e senza prefisso.

<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](IT-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Restituisce 1 se c'è una registrazione del nome specificato con il numero di argomenti specificato. Questo è un controllo del nome e dell'identità, non una conferma dei tipi di valore o della disponibilità degli oggetti di gioco.

<a id="api-uo-arm"></a>
### [UO.Arm](IT-UO-Topic-character#uo-arm)

[Carattere](IT-UO-Topic-character)

Rimuove tutte le armi, quindi si arma con il set my_name, precedentemente memorizzato dal comando SetArm.

<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](IT-UO-Topic-shops-vendors#uo-autobuy)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Installa un hook automatico per l'acquisto dai fornitori.

<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](IT-UO-Topic-shops-vendors#uo-autobuyex)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Versione ampliata di AutoBuy con filtro aggiuntivo per prezzo e nome dell'articolo.

<a id="api-uo-autosell"></a>
### [UO.AutoSell](IT-UO-Topic-shops-vendors#uo-autosell)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Imposta un hook automatico per la vendita ai venditori.

<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](IT-UO-Topic-combat#uo-bandageself)

[Combattimento](IT-UO-Topic-combat)

Tenta di usare bende sul personaggio attuale.

<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](IT-UO-Topic-books#uo-booksetheader)

[Libri](IT-UO-Topic-books)

Finds the currently open `ModernBookGump`, verifies that it is editable, updates the visible title/author controls and sends `Send_BookHeaderChanged` (or the old-protocol header packet when required by the client version).

<a id="api-uo-bow"></a>
### [UO.Bow](IT-UO-Topic-speech-chat#uo-bow)

[Parlato e chat](IT-UO-Topic-speech-chat)

Esegue il gesto dell'"inchino": il personaggio si inchina.

<a id="api-uo-boxhack"></a>
### [UO.BoxHack](IT-UO-Topic-conversion-compatibility#uo-boxhack)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Comando obsoleto per correggere un altro client nativo. In ClassicUO stampa solo un messaggio che tale patch non è richiesta. Non altera il movimento, la parola o i contenitori.

<a id="api-uo-buy"></a>
### [UO.Buy](IT-UO-Topic-shops-vendors#uo-buy)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Al nome del venditore name aggiunge la parola chiave acquisto dal file injection.ini (solitamente acquista) e pronuncia questa frase, dopodiché acquista le cose secondo l'elenco nel menu acquisti, che il venditore mostrerà.

<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](IT-UO-Topic-mobiles#uo-canchangename)

[Personaggi e creature](IT-UO-Topic-mobiles)

Restituisce un puntatore alla possibilità di modificare il nome del carattere specificato.

<a id="api-uo-checklag"></a>
### [UO.CheckLag](IT-UO-Topic-client-connection#uo-checklag)

[Cliente e connessione](IT-UO-Topic-client-connection)

Sends a tokenized 0x73 ping packet and waits for the matching server echo up to timeoutMS. It does not substitute IsOnline() for a network round trip.

<a id="api-uo-checklos"></a>
### [UO.CheckLOS](IT-UO-Topic-world-geometry#uo-checklos)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Un risultato positivo richiede il raggiungimento di un punto finale. Il superamento del limite di attraversamento e le coordinate non valide non sono considerati un successo.

<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](IT-UO-Topic-client-ui#uo-circletrans)

[Client UI](IT-UO-Topic-client-ui)

Modifica lo stato della casella di controllo nelle opzioni del client Transparency Circle.

<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](IT-UO-Topic-client-ui#uo-clearfigures)

[Client UI](IT-UO-Topic-client-ui)

Clears every client-side map figure created through the C# `AddFigure` API. Normal World Map marker files/user markers are not affected.

<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](IT-UO-Topic-client-ui#uo-clearinfowindow)

[Client UI](IT-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeuo"></a>
### [UO.CloseUO](IT-UO-Topic-client-connection#uo-closeuo)

[Cliente e connessione](IT-UO-Topic-client-connection)

Chiudi la finestra del client Ultima Online.

<a id="api-uo-concolor"></a>
### [UO.ConColor](IT-UO-Topic-client-ui#uo-concolor)

[Client UI](IT-UO-Topic-client-ui)

Cambia il colore del testo che Injection scrive nella console.

<a id="api-uo-connect"></a>
### [UO.Connect](IT-UO-Topic-client-connection#uo-connect)

[Cliente e connessione](IT-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](IT-UO-Topic-menus-context-menus#uo-consoleentryreply)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](IT-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](IT-UO-Topic-world-geometry#uo-convertintegertoflags)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-disarm"></a>
### [UO.Disarm](IT-UO-Topic-character#uo-disarm)

[Carattere](IT-UO-Topic-character)

Rimuove gli oggetti da entrambe le mani (destra e sinistra) nello zaino del personaggio.

<a id="api-uo-disconnect"></a>
### [UO.Disconnect](IT-UO-Topic-client-connection#uo-disconnect)

[Cliente e connessione](IT-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-dismount"></a>
### [UO.Dismount](IT-UO-Topic-character#uo-dismount)

[Carattere](IT-UO-Topic-character)

Scendi da cavallo e metti una "sella" nello zaino: un oggetto associato al cavallo, vedi.

<a id="api-uo-dist"></a>
### [UO.Dist](IT-UO-Topic-world-geometry#uo-dist)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Restituisce la distanza in porzioni tra due punti (X1, Y1) e (X2, Y2).

<a id="api-uo-drag"></a>
### [UO.Drag](IT-UO-Topic-items#uo-drag)

[Oggetti](IT-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dump"></a>
### [UO.Dump](IT-UO-Topic-diagnostics-introspection#uo-dump)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Scrive tutte le cose conosciute nel mondo in un file di registro, indicando i parametri principali.

<a id="api-uo-dye"></a>
### [UO.Dye](IT-UO-Topic-items#uo-dye)

[Oggetti](IT-UO-Topic-items)

Vecchio comando mantenuto per compatibilità.

<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](IT-UO-Topic-speech-chat#uo-emoteaction)

[Parlato e chat](IT-UO-Topic-speech-chat)

Passa il nome della stringa dell'animazione/azione a GameActions.EmoteAction. Questa è un'azione del personaggio, non la stampa di testo normale in un diario.

<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](IT-UO-Topic-conversion-compatibility#uo-euo2id)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Decodifica la lettera EasyUO in un identificatore numerico. Entrambi i comandi utilizzano DecodeEasyUoId; il risultato è int, non una stringa esadecimale.

<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](IT-UO-Topic-conversion-compatibility#uo-euo2inj)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Converte la notazione letterale serial EasyUO (radicale 26, A=0) nella stringa esadecimale Injection. Le lettere non fanno distinzione tra maiuscole e minuscole; i caratteri non alfabetici vengono saltati. La funzione inversa è Inj2EUO.

<a id="api-uo-exists"></a>
### [UO.Exists](IT-UO-Topic-items#uo-exists)

[Oggetti](IT-UO-Topic-items)

Controlla se serial è presente nel mondo client caricato: 1 - oggetto trovato, 0 - no. L'overload della stringa risolve innanzitutto il nome dell'oggetto. L'assenza dal mondo client non costituisce prova della cancellazione sul server.

<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](IT-UO-Topic-diagnostics-introspection#uo-extendedinfo)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Restituisce informazioni estese su un carattere come voce TExtendedInfo.

<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](IT-UO-Topic-client-ui#uo-fillinfowindow)

[Client UI](IT-UO-Topic-client-ui)

Writes to the Info Window through the client text-information route. It does not merely emit a normal in-game/system chat message.

<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](IT-UO-Topic-client-ui#uo-fillnewwindow)

[Client UI](IT-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](IT-UO-Topic-speech-chat#uo-filterspeech)

[Parlato e chat](IT-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](IT-UO-Topic-sound-visual-environment#uo-filterweather)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Abilita/disabilita l'autorizzazione a modificare il meteo.

<a id="api-uo-fixtalk"></a>
### [UO.FixTalk](IT-UO-Topic-speech-chat#uo-fixtalk)

[Parlato e chat](IT-UO-Topic-speech-chat)

Comando obsoleto per correggere un altro client nativo. In ClassicUO stampa solo un messaggio che tale patch non è richiesta. Non altera il movimento, la parola o i contenitori.

<a id="api-uo-flying"></a>
### [UO.Flying](IT-UO-Topic-character#uo-flying)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-fontcolor"></a>
### [UO.FontColor](IT-UO-Topic-client-ui#uo-fontcolor)

[Client UI](IT-UO-Topic-client-ui)

Imposta il colore del parlato del tuo personaggio.

<a id="api-uo-forget"></a>
### [UO.Forget](IT-UO-Topic-items#uo-forget)

[Oggetti](IT-UO-Topic-items)

Rimuove un oggetto dalla memoria dell'Injection.

<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](IT-UO-Topic-journal#uo-foundedparamid)

[Journal](IT-UO-Topic-journal)

Compatibility alias for the pattern-selection state used by journal searches. For `'first|second|third'`, matching `second` sets `FoundedParamId()` to `1`. It no longer exposes the internal ClassicUO journal text/message type.

<a id="api-uo-frozen"></a>
### [UO.Frozen](IT-UO-Topic-character#uo-frozen)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-funrunning"></a>
### [UO.FunRunning](IT-UO-Topic-scripts-runtime#uo-funrunning)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Restituisce 1 se la procedura è stata trovata dal manager C# ed è attualmente in esecuzione, altrimenti 0. Argomento è il nome della procedura.

<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](IT-UO-Topic-client-connection#uo-gameserveripstring)

[Cliente e connessione](IT-UO-Topic-client-connection)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getaltname"></a>
### [UO.GetAltName](IT-UO-Topic-items#uo-getaltname)

[Oggetti](IT-UO-Topic-items)

Restituisce il "nome alternativo" dell'oggetto con ObjID.

<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](IT-UO-Topic-shops-vendors#uo-getautobuydelay)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Restituisce il ritardo (in millisecondi) applicato dopo ogni operazione di acquisto automatico tramite AutoBuy o AutoBuyEx .

<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](IT-UO-Topic-shops-vendors#uo-getautoselldelay)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Restituisce il ritardo (in millisecondi) applicato dopo ogni operazione di vendita automatica tramite AutoSell .

<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](IT-UO-Topic-buffs-effects#uo-getbuffbarinfo)

[Potenziamenti ed effetti](IT-UO-Topic-buffs-effects)

Restituisce un elenco dei buff e debuff attivi del personaggio.

<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](IT-UO-Topic-localization#uo-getcliloc)

[Localizzazione](IT-UO-Topic-localization)

Restituisce il testo del tooltip di un oggetto con ObjID come stringa già pronta.

<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](IT-UO-Topic-localization#uo-getclilocbyid)

[Localizzazione](IT-UO-Topic-localization)

Restituisce una stringa cliloc localizzata al ClilocID specificato.

<a id="api-uo-getcolor"></a>
### [UO.GetColor](IT-UO-Topic-items#uo-getcolor)

[Oggetti](IT-UO-Topic-items)

Restituisce il colore (hue) dell'oggetto con ObjID .

<a id="api-uo-getcontent"></a>
### [UO.GetContent](IT-UO-Topic-containers#uo-getcontent)

[Contenitori](IT-UO-Topic-containers)

Restituisce il contenuto del contenitore con ID come array di voci TContentItemData.

<a id="api-uo-getdex"></a>
### [UO.GetDex](IT-UO-Topic-character#uo-getdex)

[Carattere](IT-UO-Topic-character)

Reads Dexterity from `PlayerMobile`. `UO.GetDex()` is equivalent to reading the active player's value. `UO.GetDex(self)` reads the same value.

<a id="api-uo-getdir"></a>
### [UO.GetDir](IT-UO-Topic-movement#uo-getdir)

[Movimento](IT-UO-Topic-movement)

Restituisce un parametro oggetto (personaggio del giocatore per impostazione predefinita) - direzione, da 0 a 7

<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](IT-UO-Topic-profiles-configuration#uo-geteasyuo)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Restituisce il valore della variabile globale EasyUO tramite il suo indice num .

<a id="api-uo-getflags"></a>
### [UO.GetFlags](IT-UO-Topic-items#uo-getflags)

[Oggetti](IT-UO-Topic-items)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getflying"></a>
### [UO.GetFlying](IT-UO-Topic-character-Part-2#uo-getflying)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](IT-UO-Topic-character-Part-2#uo-getfrozen)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](IT-UO-Topic-items#uo-getgraphic)

[Oggetti](IT-UO-Topic-items)

Restituisce un parametro oggetto (personaggio del giocatore per impostazione predefinita) - tipo di oggetto

<a id="api-uo-getinfo"></a>
### [UO.GetInfo](IT-UO-Topic-diagnostics-introspection#uo-getinfo)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Nell'implementazione attuale, prende la stringa esatta "carattere" e restituisce il nome del suo carattere. Per qualsiasi altro valore, restituisce la stringa "UNKNOWN". Questo non è un comando della finestra Info, né una query di proprietà arbitraria di uso generale.

<a id="api-uo-getint"></a>
### [UO.GetInt](IT-UO-Topic-character-Part-2#uo-getint)

[Carattere](IT-UO-Topic-character)

Reads Intelligence from `PlayerMobile`. `UO.GetInt()` is equivalent to reading the active player's value. `UO.GetInt(self)` reads the same value.

<a id="api-uo-getlocked"></a>
### [UO.GetLocked](IT-UO-Topic-items#uo-getlocked)

[Oggetti](IT-UO-Topic-items)

Legge il flag di paralisi del personaggio caricato: 1 - IsParalyzed è impostato, altrimenti 0. Non controlla le serrature del baule o delle porte.

<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](IT-UO-Topic-world-geometry#uo-getmapcell)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getmobile"></a>
### [UO.GetMobile](IT-UO-Topic-mobiles#uo-getmobile)

[Personaggi e creature](IT-UO-Topic-mobiles)

Restituisce dati dettagliati sul cellulare da ID come record TMobileData.

<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](IT-UO-Topic-mobiles#uo-getmobiles)

[Personaggi e creature](IT-UO-Topic-mobiles)

Enumera solo i World.Mobiles caricati; Sono esclusi gli oggetti Item ordinari. I filtri opzionali e l'ordine più vicino vengono applicati dal Search Core condiviso.

<a id="api-uo-getname"></a>
### [UO.GetName](IT-UO-Topic-items#uo-getname)

[Oggetti](IT-UO-Topic-items)

Restituisce il nome dell'oggetto con ObjID .

<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](IT-UO-Topic-character-Part-2#uo-getparalisa)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](IT-UO-Topic-character-Part-2#uo-getparalysed)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](IT-UO-Topic-character-Part-2#uo-getparalyzed)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getparent"></a>
### [UO.GetParent](IT-UO-Topic-containers#uo-getparent)

[Contenitori](IT-UO-Topic-containers)

Restituisce ID del contenitore padre dell'oggetto con ObjID .

<a id="api-uo-getprice"></a>
### [UO.GetPrice](IT-UO-Topic-shops-vendors#uo-getprice)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Restituisce il prezzo di un oggetto con ObjID .

<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](IT-UO-Topic-items#uo-getquantity)

[Oggetti](IT-UO-Topic-items)

Restituisce la dimensione dello stack (conteggio) dell'oggetto con ObjID .

<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](IT-UO-Topic-quests-virtues#uo-getquestarrow)

[Missioni e virtù](IT-UO-Topic-quests-virtues)

Returns the quest-arrow state directly as [exists, x, y]. This is the C# adaptation of the historical Pascal var/out point.

<a id="api-uo-getresist"></a>
### [UO.GetResist](IT-UO-Topic-character-Part-2#uo-getresist)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getrun"></a>
### [UO.GetRun](IT-UO-Topic-movement#uo-getrun)

[Movimento](IT-UO-Topic-movement)

Restituisce un parametro dell'oggetto (per impostazione predefinita - il personaggio del giocatore) - se è in esecuzione.

<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](IT-UO-Topic-character-Part-3#uo-getstatlockstate)

[Carattere](IT-UO-Topic-character)

Restituisce lo stato di blocco della caratteristica specificata.

<a id="api-uo-getstr"></a>
### [UO.GetStr](IT-UO-Topic-character-Part-3#uo-getstr)

[Carattere](IT-UO-Topic-character)

Reads Strength from `PlayerMobile`. `UO.GetStr()` is equivalent to reading the active player's value. `UO.GetStr(self)` reads the same value.

<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](IT-UO-Topic-world-geometry#uo-getsurfacez)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Restituisce l'altezza media della superficie (Z) delle tessere del paesaggio in un punto della mappa specificato.

<a id="api-uo-gettitle"></a>
### [UO.GetTitle](IT-UO-Topic-character-Part-3#uo-gettitle)

[Carattere](IT-UO-Topic-character)

Restituisce il titolo (suffisso) di un oggetto o mobile con l'ObjID specificato.

<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](IT-UO-Topic-items#uo-gettooltip)

[Oggetti](IT-UO-Topic-items)

Reads the current Object Property List. If the OPL is not cached yet, C# requests it from the shard and waits up to approximately **200 ms**, polling without blocking the ClassicUO UI thread. If data arrives, the object name and property text are combined into one string.

<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](IT-UO-Topic-items#uo-gettooltiprec)

[Oggetti](IT-UO-Topic-items)

If structured OPL data is not cached, requests it and waits up to approximately **120 ms** without blocking the UI thread.

<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](IT-UO-Topic-localization#uo-getusercodepage)

[Localizzazione](IT-UO-Topic-localization)

Restituisce la codifica CodePage Encoding.Default del runtime .NET corrente. Non si tratta di un cambio di lingua del client o di una promessa di codifica di Windows ANSI; moderno .NET di solito restituisce UTF-8 (65001).

<a id="api-uo-getword"></a>
### [UO.GetWord](IT-UO-Topic-files-json-data#uo-getword)

[File / JSON / Dati](IT-UO-Topic-files-json-data)

Divide una stringa in parole e restituisce la parola con indice DA ZERO. Senza delimitatore vengono utilizzati gli spazi bianchi e le parti vuote vengono rimosse. Un indice irraggiungibile restituisce una stringa vuota.

<a id="api-uo-ground"></a>
### [UO.Ground](IT-UO-Topic-containers#uo-ground)

[Contenitori](IT-UO-Topic-containers)

Restituisce un valore speciale che indica il terreno come obiettivo o destinazione nella gestione degli elementi e nei metodi di ricerca.

<a id="api-uo-help"></a>
### [UO.Help](IT-UO-Topic-diagnostics-introspection#uo-help)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Stampa un suggerimento sull'utilizzo di UO.* e il percorso del Manuale nelle impostazioni di C#. Questo è un suggerimento rapido, non un download di aiuto da Internet.

<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](IT-UO-Topic-client-ui#uo-helprequest)

[Client UI](IT-UO-Topic-client-ui)

Invia una richiesta al server per visualizzare una finestra di aiuto (simile a premere il pulsante "Help" nel client di gioco).

<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](IT-UO-Topic-conversion-compatibility#uo-hex2int)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](IT-UO-Topic-http#uo-http_body)

[HTTP](IT-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](IT-UO-Topic-http#uo-http_get)

[HTTP](IT-UO-Topic-http)

Performs an HTTP GET. The one-argument form returns/uses the registered text semantics; the LStream overload writes raw response bytes to a supported C# MemoryStream/File target.

<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](IT-UO-Topic-http#uo-http_header)

[HTTP](IT-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](IT-UO-Topic-http#uo-http_post)

[HTTP](IT-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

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

Converte 32-bit serial in notazione letterale con base 26 (A=0). Serial=0 dà "A". La funzione inversa è EUO2Inj.

<a id="api-uo-inparty"></a>
### [UO.InParty](IT-UO-Topic-party#uo-inparty)

[Gruppo](IT-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-int"></a>
### [UO.Int](IT-UO-Topic-character-Part-3#uo-int)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](IT-UO-Topic-conversion-compatibility#uo-int2hex)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](IT-UO-Topic-party#uo-invitetoparty)

[Gruppo](IT-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-isfemale"></a>
### [UO.IsFemale](IT-UO-Topic-character-Part-3#uo-isfemale)

[Carattere](IT-UO-Topic-character)

true se il personaggio o la creatura selezionata ha impostato il flag di genere femminile; altrimenti false.

<a id="api-uo-isflying"></a>
### [UO.IsFlying](IT-UO-Topic-character-Part-3#uo-isflying)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](IT-UO-Topic-character-Part-3#uo-isfrozen)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-ishouse"></a>
### [UO.IsHouse](IT-UO-Topic-multis-houses#uo-ishouse)

[Multi e case](IT-UO-Topic-multis-houses)

Restituisce true se l'oggetto specificato è un multi-oggetto (casa, nave o altra struttura multi-tile), false altrimenti.

<a id="api-uo-ismovable"></a>
### [UO.IsMovable](IT-UO-Topic-items#uo-ismovable)

[Oggetti](IT-UO-Topic-items)

Restituisce true se l'oggetto specificato è mobile, altrimenti false .

<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](IT-UO-Topic-character-Part-3#uo-isparalysed)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](IT-UO-Topic-character-Part-3#uo-isparalyzed)

[Carattere](IT-UO-Topic-character)

true, se il personaggio o la creatura selezionata è paralizzata (congelata); altrimenti false.

<a id="api-uo-isrunning"></a>
### [UO.IsRunning](IT-UO-Topic-movement#uo-isrunning)

[Movimento](IT-UO-Topic-movement)

true se il personaggio o la creatura selezionata sta attualmente correndo; altrimenti false.

<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](IT-UO-Topic-character-Part-3#uo-isyellowhits)

[Carattere](IT-UO-Topic-character)

Restituisce true se il cellulare specificato ha una barra della salute gialla (che indica invulnerabilità o stato speciale), altrimenti false .

<a id="api-uo-keypress"></a>
### [UO.KeyPress](IT-UO-Topic-mouse-keyboard#uo-keypress)

[Mouse e tastiera](IT-UO-Topic-mouse-keyboard)

Emula la sequenza di tasti utilizzando il codice del tasto virtuale di Windows. Il conteggio e il ritardo opzionali specificano il numero di ripetizioni e il ritardo dopo ogni pressione: per impostazione predefinita 1 e 105 ms. Press è un alias di KeyPress. L'input viene ricevuto dalla finestra del sistema operativo attivo; Il comando stesso non attiva il client.

<a id="api-uo-launch"></a>
### [UO.Launch](IT-UO-Topic-scripts-runtime#uo-launch)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Esegue il nome file del programma esterno con il parametro parametri

<a id="api-uo-light"></a>
### [UO.Light](IT-UO-Topic-sound-visual-environment#uo-light)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Cambia l'illuminazione nel gioco.

<a id="api-uo-lineid"></a>
### [UO.LineID](IT-UO-Topic-journal#uo-lineid)

[Journal](IT-UO-Topic-journal)

Restituisce il numero di serie (ID) dell'altoparlante dall'ultima voce di registro trovata.

<a id="api-uo-lineindex"></a>
### [UO.LineIndex](IT-UO-Topic-journal#uo-lineindex)

[Journal](IT-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-linename"></a>
### [UO.LineName](IT-UO-Topic-journal#uo-linename)

[Journal](IT-UO-Topic-journal)

Restituisce il nome dell'oratore dall'ultima voce di registro trovata.

<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](IT-UO-Topic-world-geometry-Part-2#uo-losoptions)

[Mondo e geometria](IT-UO-Topic-world-geometry)

`LOSOptions` is no longer a state-only setting. `UO.CheckLOS(...)` consumes the current value on every check. The C# implementation evaluates the currently loaded ClassicUO map, land, static, multi and world-item tile data. Walls and impassable tiles block LOS; RunUO mode also respects `NoShoot`; POL can opt into `NoShoot` and window-through behavior with the flags above.

<a id="api-uo-mfgi"></a>
### [UO.MFGI](IT-UO-Topic-search-Part-2#uo-mfgi)

[Cerca](IT-UO-Topic-search)

Visualizza l'elenco corrente dei serial trovati tramite | nel formato 0xXXXXXXXXX. Non avvia una nuova ricerca.

<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](IT-UO-Topic-mobiles#uo-mobilecanberenamed)

[Personaggi e creature](IT-UO-Topic-mobiles)

Restituisce true se il cellulare specificato può essere rinominato (ad esempio, animale domestico o follower), altrimenti false .

<a id="api-uo-morph"></a>
### [UO.Morph](IT-UO-Topic-client-ui#uo-morph)

[Client UI](IT-UO-Topic-client-ui)

Cambia il corpo del tuo personaggio nel tipo specificato.

<a id="api-uo-msg"></a>
### [UO.Msg](IT-UO-Topic-speech-chat#uo-msg)

[Parlato e chat](IT-UO-Topic-speech-chat)

Invia testo al server.

<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](IT-UO-Topic-movement-Part-2#uo-opendoor)

[Movimento](IT-UO-Topic-movement)

Invia una richiesta al server per aprire la porta al personaggio.

<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](IT-UO-Topic-character-Part-4#uo-paralyzed)

[Carattere](IT-UO-Topic-character)

Restituisce true se il proprio personaggio è attualmente paralizzato (congelato), false altrimenti.

<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](IT-UO-Topic-party#uo-partyacceptinvite)

[Gruppo](IT-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](IT-UO-Topic-party#uo-partycanlootme)

[Gruppo](IT-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](IT-UO-Topic-party#uo-partydeclineinvite)

[Gruppo](IT-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](IT-UO-Topic-party#uo-partyleave)

[Gruppo](IT-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-picking"></a>
### [UO.Picking](IT-UO-Topic-items-Part-2#uo-picking)

[Oggetti](IT-UO-Topic-items)

Restituisce 1 se il cursore del client tiene un elemento selezionato, 0 altrimenti. Questo è lo stato dell'operazione di trasferimento, non lo stato della destinazione.

<a id="api-uo-playwav"></a>
### [UO.PlayWav](IT-UO-Topic-sound-visual-environment#uo-playwav)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Riproduce il file WAV in modo asincrono.

<a id="api-uo-predictedx"></a>
### [UO.PredictedX](IT-UO-Topic-movement-Part-2#uo-predictedx)

[Movimento](IT-UO-Topic-movement)

Restituisce la coordinata X prevista di un carattere in base al percorso di movimento corrente.

<a id="api-uo-predictedy"></a>
### [UO.PredictedY](IT-UO-Topic-movement-Part-2#uo-predictedy)

[Movimento](IT-UO-Topic-movement)

Restituisce la coordinata Y prevista di un carattere in base al percorso di movimento corrente.

<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](IT-UO-Topic-movement-Part-2#uo-predictedz)

[Movimento](IT-UO-Topic-movement)

Restituisce la coordinata Z prevista (altezza) di un carattere in base al percorso di movimento corrente.

<a id="api-uo-press"></a>
### [UO.Press](IT-UO-Topic-mouse-keyboard#uo-press)

[Mouse e tastiera](IT-UO-Topic-mouse-keyboard)

Emula la sequenza di tasti utilizzando il codice del tasto virtuale di Windows. Il conteggio e il ritardo opzionali specificano il numero di ripetizioni e il ritardo dopo ogni pressione: per impostazione predefinita 1 e 105 ms. Press è un alias di KeyPress. L'input viene ricevuto dalla finestra del sistema operativo attivo; Il comando stesso non attiva il client.

<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](IT-UO-Topic-proxy#uo-proxyip)

[Proxy](IT-UO-Topic-proxy)

Reports proxy state only. It deliberately does **not** return the game-server IP as a fake proxy address.

<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](IT-UO-Topic-proxy#uo-proxyport)

[Proxy](IT-UO-Topic-proxy)

Reports proxy state only and does not mirror the game-server port.

<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](IT-UO-Topic-quests-virtues#uo-questrequest)

[Missioni e virtù](IT-UO-Topic-quests-virtues)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-random"></a>
### [UO.Random](IT-UO-Topic-files-json-data#uo-random)

[File / JSON / Dati](IT-UO-Topic-files-json-data)

Restituisce un numero intero casuale nell'intervallo 0..maxnumber

<a id="api-uo-rename"></a>
### [UO.Rename](IT-UO-Topic-mobiles#uo-rename)

[Personaggi e creature](IT-UO-Topic-mobiles)

Invia una richiesta per rinominare il personaggio mobile in newName. Il server decide se è consentita la ridenominazione. Il comando non restituisce nulla.

<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](IT-UO-Topic-mobiles#uo-renamemobile)

[Personaggi e creature](IT-UO-Topic-mobiles)

Invia una richiesta al server per rinominare il cellulare specificato.

<a id="api-uo-requeststats"></a>
### [UO.RequestStats](IT-UO-Topic-character-Part-4#uo-requeststats)

[Carattere](IT-UO-Topic-character)

Invia un pacchetto di richiesta di stato al server per il cellulare specificato.

<a id="api-uo-resend"></a>
### [UO.Resend](IT-UO-Topic-client-connection#uo-resend)

[Cliente e connessione](IT-UO-Topic-client-connection)

Aggiorna almeno le coordinate esatte del personaggio, e su molti frammenti anche gli oggetti circostanti.

<a id="api-uo-salute"></a>
### [UO.Salute](IT-UO-Topic-speech-chat#uo-salute)

[Parlato e chat](IT-UO-Topic-speech-chat)

Esegue un'animazione (emozione) di fuochi d'artificio per il personaggio.

<a id="api-uo-scanint"></a>
### [UO.ScanInt](IT-UO-Topic-conversion-compatibility#uo-scanint)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-set"></a>
### [UO.Set](IT-UO-Topic-profiles-configuration#uo-set)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

In questa implementazione, vengono modificate solo tre impostazioni denominate: finddistance (distanza di ricerca), grabdelay (ritardo di trasferimento in ms), equipfordress (modalità attrezzatura quando Dress). I nomi vengono confrontati senza distinzione tra maiuscole e minuscole. Gli sovraccarichi numerici e di stringa utilizzano lo stesso percorso; la stringa supporta 0x/0X, il numero non valido diventa 0. Un nome sconosciuto non modifica le impostazioni e non causa errori. Questo non è un setter universale di tutti i valori di runtime 310.

<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](IT-UO-Topic-character-Part-4#uo-setarextparams)

[Carattere](IT-UO-Topic-character)

The values are no longer stored as inert runtime-only strings. C# passes them into the actual ClassicUO reconnect selection pipeline:

<a id="api-uo-setarm"></a>
### [UO.SetArm](IT-UO-Topic-character-Part-4#uo-setarm)

[Carattere](IT-UO-Topic-character)

Ricorda l'arma equipaggiata sul personaggio con il nome impostato Name.

<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](IT-UO-Topic-shops-vendors#uo-setautobuydelay)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Imposta il ritardo (in millisecondi) tra gli acquisti automatici attivati ​​da AutoBuy / AutoBuyEx .

<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](IT-UO-Topic-shops-vendors#uo-setautoselldelay)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Imposta il ritardo (in millisecondi) tra le vendite automatiche attivate da AutoSell .

<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](IT-UO-Topic-search-Part-2#uo-setbadlocation)

[Cerca](IT-UO-Topic-search)

Contrassegna una tessera della mappa come impraticabile per il sistema di ricerca del percorso.

<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](IT-UO-Topic-containers#uo-setcatchbag)

[Contenitori](IT-UO-Topic-containers)

Designa un contenitore come "sacco di raccolta": tutti gli oggetti ricevuti dal personaggio (bottino, scambio, ecc.) vengono automaticamente spostati in questo contenitore.

<a id="api-uo-setdefault"></a>
### [UO.SetDefault](IT-UO-Topic-profiles-configuration#uo-setdefault)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Il comando viene utilizzato per impostare la runa predefinita nel runbook standard.

<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](IT-UO-Topic-profiles-configuration#uo-seteasyuo)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Scrive il valore nel registro generale di EasyUO (solo Windows).

<a id="api-uo-setevent"></a>
### [UO.SetEvent](IT-UO-Topic-scripts-runtime#uo-setevent)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Registers or removes a legacy C# event handler. Registration captures the current state and does **not** execute the handler immediately. Supported live events are `SeeNewPlayer`, `Death`, `ChangeHitPoints`, `ChangeMana`, and `ChangeStamina`; they are evaluated while the script yields through `UO.Wait`. `repeat=false/0` is one-shot and is automatically disabled after the first matching transition; `repeat=true/1` remains armed. For historical compatibility, a non-numeric third argument such as `'exec OnChange'` is treated as the handler name and enables repeating mode.

<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](IT-UO-Topic-scripts-runtime#uo-seteventproc)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Registers a repeating handler through the same live-state event engine as `UO.SetEvent`. `Procname=''` unregisters the event. Registration does not execute the handler immediately; the handler is evaluated on subsequent `UO.Wait` yields when the documented event transition occurs.

<a id="api-uo-setrec"></a>
### [UO.SetRec](IT-UO-Topic-record-playback#uo-setrec)

[Registra/Riproduci](IT-UO-Topic-record-playback)

`UO.SetRec()` is the one-shot recorder. It clears the previous recording, arms capture, then lets the next compatible legacy `UO.*` command execute normally while storing the command name together with its typed arguments. The recorder disarms immediately after that one capture; `UO.UseRec()` replays the saved action.

<a id="api-uo-setseason"></a>
### [UO.SetSeason](IT-UO-Topic-sound-visual-environment#uo-setseason)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Imposta la stagione in base a season_num: 0 - default (attuale) 1 - primavera 2 - estate 3 - autunno 4 - inverno 5 - desolazione (siccità)

<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](IT-UO-Topic-client-ui#uo-setshowz)

[Client UI](IT-UO-Topic-client-ui)

Salva il flag locale showZ (0/1). Questo flag non è collegato al rendering: il comando in sé non include la visualizzazione dell'altezza. Non dovrebbe essere descritto come un interruttore attivo UI.

<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](IT-UO-Topic-client-ui#uo-setsilentmode)

[Client UI](IT-UO-Topic-client-ui)

Controls automatic diagnostic output to the Info Window. When silent mode is disabled (`false`), Gump description/query helpers may both return their data and mirror the lines into the Info Window. When silent mode is enabled (`true`), those helpers return data without automatic Info Window output.

<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](IT-UO-Topic-character-Part-4#uo-setstatlockstate)

[Carattere](IT-UO-Topic-character)

Invia una richiesta al server per modificare lo stato di blocco delle caratteristiche di un personaggio.

<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](IT-UO-Topic-character-Part-4#uo-setstatstate)

[Carattere](IT-UO-Topic-character)

Alias ​​​​per SetStatLockState .

<a id="api-uo-shardname"></a>
### [UO.ShardName](IT-UO-Topic-client-connection#uo-shardname)

[Cliente e connessione](IT-UO-Topic-client-connection)

Restituisce il nome del frammento a cui il personaggio è attualmente connesso (o è stato connesso l'ultima volta).

<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](IT-UO-Topic-conversion-compatibility#uo-shutdownwindows)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Un nome compatibile registrato a cui è esplicitamente vietata l'esecuzione in ClassicUO: genera NativeSubrutineException. Windows non si spegne. Non utilizzare come comando di arresto del sistema funzionante.

<a id="api-uo-snap"></a>
### [UO.Snap](IT-UO-Topic-client-ui#uo-snap)

[Client UI](IT-UO-Topic-client-ui)

Salva uno snapshot del client tramite TakeScreenshot. Senza argomenti, vengono selezionati il ​​nome standard, qualità=100 e includeUi=1. la qualità è limitata a 1–100; includeUi determina se l'interfaccia è abilitata. Restituisce il risultato di un'operazione di salvataggio del client.

<a id="api-uo-snoop"></a>
### [UO.Snoop](IT-UO-Topic-skills#uo-snoop)

[Abilità](IT-UO-Topic-skills)

Apre un contenitore vuoto, simile a Oggetto, o mostrato dal mirino se i parametri non sono specificati.

<a id="api-uo-sound"></a>
### [UO.Sound](IT-UO-Topic-sound-visual-environment#uo-sound)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Riproduce l'audio del gioco in base al numero snd.

<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](IT-UO-Topic-skills#uo-stealthcnt)

[Abilità](IT-UO-Topic-skills)

Restituisce il numero di passi effettuati dal personaggio in modalità Stealth.

<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](IT-UO-Topic-diagnostics-introspection#uo-clientinfo)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Returns information about the actual product version and embedded ClassicUO / BadNewbie / C# IDE runtime as `[productName, productVersion, clientPath]`. The version is sourced from the current C# IDE product version instead of the old hard-coded compatibility value `1.0`.

<a id="api-uo-Convert.ToString"></a>
### UO.Str

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](IT-UO-Topic-sound-visual-environment#uo-ticksanim)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Restituisce l'etichetta memorizzata Timer in decimi di secondo. In questa implementazione viene aggiornato, in particolare, quando il test Move() ha esito positivo. Questo non è un contatore di fotogrammi di animazione separato.

<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](IT-UO-Topic-items-Part-2#uo-ticksuse)

[Oggetti](IT-UO-Topic-items)

Restituisce l'etichetta memorizzata UO.Timer per l'applicazione dell'oggetto. L'unità è un decimo di secondo.

<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](IT-UO-Topic-character-Part-4#uo-togglefly)

[Carattere](IT-UO-Topic-character)

Cambia la modalità di volo del personaggio Gargoyle.

<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](IT-UO-Topic-character-Part-5#uo-unsetarm)

[Carattere](IT-UO-Topic-character)

Rimuove dalla memoria il set di armi memorizzato Name.

<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](IT-UO-Topic-containers#uo-unsetcatchbag)

[Contenitori](IT-UO-Topic-containers)

Reimposta l'attuale "sacchetto di raccolta".

<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](IT-UO-Topic-items-Part-2#uo-usefromground)

[Oggetti](IT-UO-Topic-items)

Cerca un oggetto del tipo e del colore specificati sul terreno, quindi lo usa (double-clic).

<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](IT-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

[Carattere](IT-UO-Topic-character)

Apre la pergamena dello stato del personaggio (Stato del personaggio, dalla finestra Paperdoll) per il cellulare specificato.

<a id="api-uo-useproxy"></a>
### [UO.UseProxy](IT-UO-Topic-proxy#uo-useproxy)

[Proxy](IT-UO-Topic-proxy)

Compatibility query for proxy mode. The current ClassicUO/C# embedded runtime does not expose a separate proxy transport, so this returns `0` rather than pretending the normal game connection is a proxy.

<a id="api-uo-userec"></a>
### [UO.UseRec](IT-UO-Topic-record-playback#uo-userec)

[Registra/Riproduci](IT-UO-Topic-record-playback)

Replays the command and typed arguments stored by the `UO.SetRec()` recorder through the same legacy compatibility dispatcher. Replay does not consume the recording, so the same action can be executed repeatedly. If no valid recording exists, `UO.UseRec()` performs no action and reports the missing recording in a connected client.

<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](IT-UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

[Carattere](IT-UO-Topic-character)

Apre lo scroller dello stato del personaggio (dalla finestra Paperdoll) per il personaggio corrente.

<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](IT-UO-Topic-quests-virtues#uo-usevirtue)

[Missioni e virtù](IT-UO-Topic-quests-virtues)

Attiva la virtù specificata.

<a id="api-uo-version"></a>
### [UO.Version](IT-UO-Topic-diagnostics-introspection#uo-version)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Prints the real C# product version from the active ClassicUO / BadNewbie / C# IDE client. The value is sourced from the live product-version bridge and is not a hard-coded compatibility placeholder.
