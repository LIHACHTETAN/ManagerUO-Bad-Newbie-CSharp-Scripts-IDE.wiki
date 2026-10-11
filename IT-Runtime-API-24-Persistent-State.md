[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# Runtime API — Stato persistente

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-adddir"></a>
### [UO.AddDir](IT-API-UO-AddDir)

[Movimento](IT-UO-Topic-movement)

Aggiunge i valori passati all'elenco di compatibilità con lo stesso nome per il runtime corrente. Gli elementi vengono serializzati tramite |; Questa è una modifica alla lista locale, non un'azione di gioco indipendente.

<a id="api-uo-addfigure"></a>
### [UO.AddFigure](IT-API-UO-AddFigure)

[Client UI](IT-UO-Topic-client-ui)

Creates a persistent client-side overlay entry used by the actual ClassicUO `WorldMapGump`. The map renders line, ellipse, rectangle, direction-arrow and text figure kinds. World-coordinate figures follow the current map transform/zoom; screen-coordinate figures are relative to the map gump. The returned ID is used by `UpdateFigure` and `RemoveFigure`.

<a id="api-uo-addgate"></a>
### [UO.AddGate](IT-API-UO-AddGate)

[Magia](IT-UO-Topic-magic)

Il comando viene utilizzato per aggiungere un addebito al runbook dell'oggetto standard.

<a id="api-uo-alarm"></a>
### [UO.Alarm](IT-API-UO-Alarm)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Stampa la parola Alarm nel syslog locale ClassicUO. Utilizzare come nota sul verificarsi di una condizione nello script.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](IT-API-UO-AlwaysRun)

[Movimento](IT-UO-Topic-movement)

Modifica lo stato della casella di controllo nelle opzioni client Esegui sempre (se il client supporta questa opzione).

<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](IT-API-UO-ApiNameExists)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Restituisce 1 se il nome del comando specificato è registrato in fase di esecuzione, 0 altrimenti. Per verificare il numero di argomenti utilizzare ApiSignatureExists, per valori senza chiamata utilizzare ApiParameterExists.

<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](IT-API-UO-ApiParameterExists)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Controlla un valore di runtime registrato o un oggetto denominato. Restituisce 1 o 0. Un nome vuoto dà 0; le opzioni con UO sono selezionate. e senza prefisso.

<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](IT-API-UO-ApiSignatureExists)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Restituisce 1 se c'è una registrazione del nome specificato con il numero di argomenti specificato. Questo è un controllo del nome e dell'identità, non una conferma dei tipi di valore o della disponibilità degli oggetti di gioco.

<a id="api-uo-arm"></a>
### [UO.Arm](IT-API-UO-Arm)

[Carattere](IT-UO-Topic-character)

Rimuove tutte le armi, quindi si arma con il set my_name, precedentemente memorizzato dal comando SetArm.

<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](IT-API-UO-AutoBuy)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Installa un hook automatico per l'acquisto dai fornitori.

<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](IT-API-UO-AutoBuyEx)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Versione ampliata di AutoBuy con filtro aggiuntivo per prezzo e nome dell'articolo.

<a id="api-uo-autosell"></a>
### [UO.AutoSell](IT-API-UO-AutoSell)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Imposta un hook automatico per la vendita ai venditori.

<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](IT-API-UO-BandageSelf)

[Combattimento](IT-UO-Topic-combat)

Tenta di usare bende sul personaggio attuale.

<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](IT-API-UO-BookSetHeader)

[Libri](IT-UO-Topic-books)

Finds the currently open `ModernBookGump`, verifies that it is editable, updates the visible title/author controls and sends `Send_BookHeaderChanged` (or the old-protocol header packet when required by the client version).

<a id="api-uo-bow"></a>
### [UO.Bow](IT-API-UO-Bow)

[Parlato e chat](IT-UO-Topic-speech-chat)

Esegue il gesto dell'"inchino": il personaggio si inchina.

<a id="api-uo-boxhack"></a>
### [UO.BoxHack](IT-API-UO-BoxHack)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Comando obsoleto per correggere un altro client nativo. In ClassicUO stampa solo un messaggio che tale patch non è richiesta. Non altera il movimento, la parola o i contenitori.

<a id="api-uo-buy"></a>
### [UO.Buy](IT-API-UO-Buy)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Al nome del venditore name aggiunge la parola chiave acquisto dal file injection.ini (solitamente acquista) e pronuncia questa frase, dopodiché acquista le cose secondo l'elenco nel menu acquisti, che il venditore mostrerà.

<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](IT-API-UO-CanChangeName)

[Personaggi e creature](IT-UO-Topic-mobiles)

Restituisce un puntatore alla possibilità di modificare il nome del carattere specificato.

<a id="api-uo-checklag"></a>
### [UO.CheckLag](IT-API-UO-CheckLag)

[Cliente e connessione](IT-UO-Topic-client-connection)

Sends a tokenized 0x73 ping packet and waits for the matching server echo up to timeoutMS. It does not substitute IsOnline() for a network round trip.

<a id="api-uo-checklos"></a>
### [UO.CheckLOS](IT-API-UO-CheckLOS)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Un risultato positivo richiede il raggiungimento di un punto finale. Il superamento del limite di attraversamento e le coordinate non valide non sono considerati un successo.

<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](IT-API-UO-CircleTrans)

[Client UI](IT-UO-Topic-client-ui)

Modifica lo stato della casella di controllo nelle opzioni del client Transparency Circle.

<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](IT-API-UO-ClearFigures)

[Client UI](IT-UO-Topic-client-ui)

Clears every client-side map figure created through the C# `AddFigure` API. Normal World Map marker files/user markers are not affected.

<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](IT-API-UO-ClearInfoWindow)

[Client UI](IT-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeuo"></a>
### [UO.CloseUO](IT-API-UO-CloseUO)

[Cliente e connessione](IT-UO-Topic-client-connection)

Chiudi la finestra del client Ultima Online.

<a id="api-uo-concolor"></a>
### [UO.ConColor](IT-API-UO-ConColor)

[Client UI](IT-UO-Topic-client-ui)

Cambia il colore del testo che Injection scrive nella console.

<a id="api-uo-connect"></a>
### [UO.Connect](IT-API-UO-Connect)

[Cliente e connessione](IT-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](IT-API-UO-ConsoleEntryReply)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](IT-API-UO-ConsoleEntryUnicodeReply)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](IT-API-UO-ConvertIntegerToFlags)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-disarm"></a>
### [UO.Disarm](IT-API-UO-Disarm)

[Carattere](IT-UO-Topic-character)

Rimuove gli oggetti da entrambe le mani (destra e sinistra) nello zaino del personaggio.

<a id="api-uo-disconnect"></a>
### [UO.Disconnect](IT-API-UO-Disconnect)

[Cliente e connessione](IT-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-dismount"></a>
### [UO.Dismount](IT-API-UO-Dismount)

[Carattere](IT-UO-Topic-character)

Scendi da cavallo e metti una "sella" nello zaino: un oggetto associato al cavallo, vedi.

<a id="api-uo-dist"></a>
### [UO.Dist](IT-API-UO-Dist)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Restituisce la distanza in porzioni tra due punti (X1, Y1) e (X2, Y2).

<a id="api-uo-drag"></a>
### [UO.Drag](IT-API-UO-Drag)

[Oggetti](IT-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dump"></a>
### [UO.Dump](IT-API-UO-Dump)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Scrive tutte le cose conosciute nel mondo in un file di registro, indicando i parametri principali.

<a id="api-uo-dye"></a>
### [UO.Dye](IT-API-UO-Dye)

[Oggetti](IT-UO-Topic-items)

Vecchio comando mantenuto per compatibilità.

<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](IT-API-UO-EmoteAction)

[Parlato e chat](IT-UO-Topic-speech-chat)

Passa il nome della stringa dell'animazione/azione a GameActions.EmoteAction. Questa è un'azione del personaggio, non la stampa di testo normale in un diario.

<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](IT-API-UO-EUO2ID)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Decodifica la lettera EasyUO in un identificatore numerico. Entrambi i comandi utilizzano DecodeEasyUoId; il risultato è int, non una stringa esadecimale.

<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](IT-API-UO-EUO2Inj)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Converte la notazione letterale serial EasyUO (radicale 26, A=0) nella stringa esadecimale Injection. Le lettere non fanno distinzione tra maiuscole e minuscole; i caratteri non alfabetici vengono saltati. La funzione inversa è Inj2EUO.

<a id="api-uo-exists"></a>
### [UO.Exists](IT-API-UO-Exists)

[Oggetti](IT-UO-Topic-items)

Controlla se serial è presente nel mondo client caricato: 1 - oggetto trovato, 0 - no. L'overload della stringa risolve innanzitutto il nome dell'oggetto. L'assenza dal mondo client non costituisce prova della cancellazione sul server.

<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](IT-API-UO-ExtendedInfo)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Restituisce informazioni estese su un carattere come voce TExtendedInfo.

<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](IT-API-UO-FillInfoWindow)

[Client UI](IT-UO-Topic-client-ui)

Writes to the Info Window through the client text-information route. It does not merely emit a normal in-game/system chat message.

<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](IT-API-UO-FillNewWindow)

[Client UI](IT-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](IT-API-UO-FilterSpeech)

[Parlato e chat](IT-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](IT-API-UO-FilterWeather)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Abilita/disabilita l'autorizzazione a modificare il meteo.

<a id="api-uo-fixtalk"></a>
### [UO.FixTalk](IT-API-UO-FixTalk)

[Parlato e chat](IT-UO-Topic-speech-chat)

Comando obsoleto per correggere un altro client nativo. In ClassicUO stampa solo un messaggio che tale patch non è richiesta. Non altera il movimento, la parola o i contenitori.

<a id="api-uo-flying"></a>
### [UO.Flying](IT-API-UO-Flying)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-fontcolor"></a>
### [UO.FontColor](IT-API-UO-FontColor)

[Client UI](IT-UO-Topic-client-ui)

Imposta il colore del parlato del tuo personaggio.

<a id="api-uo-forget"></a>
### [UO.Forget](IT-API-UO-Forget)

[Oggetti](IT-UO-Topic-items)

Rimuove un oggetto dalla memoria dell'Injection.

<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](IT-API-UO-FoundedParamId)

[Journal](IT-UO-Topic-journal)

Compatibility alias for the pattern-selection state used by journal searches. For `'first|second|third'`, matching `second` sets `FoundedParamId()` to `1`. It no longer exposes the internal ClassicUO journal text/message type.

<a id="api-uo-frozen"></a>
### [UO.Frozen](IT-API-UO-Frozen)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-funrunning"></a>
### [UO.FunRunning](IT-API-UO-FunRunning)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Restituisce 1 se la procedura è stata trovata dal manager C# ed è attualmente in esecuzione, altrimenti 0. Argomento è il nome della procedura.

<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](IT-API-UO-GameServerIPString)

[Cliente e connessione](IT-UO-Topic-client-connection)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getaltname"></a>
### [UO.GetAltName](IT-API-UO-GetAltName)

[Oggetti](IT-UO-Topic-items)

Restituisce il "nome alternativo" dell'oggetto con ObjID.

<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](IT-API-UO-GetAutoBuyDelay)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Restituisce il ritardo (in millisecondi) applicato dopo ogni operazione di acquisto automatico tramite AutoBuy o AutoBuyEx .

<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](IT-API-UO-GetAutoSellDelay)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Restituisce il ritardo (in millisecondi) applicato dopo ogni operazione di vendita automatica tramite AutoSell .

<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](IT-API-UO-GetBuffBarInfo)

[Potenziamenti ed effetti](IT-UO-Topic-buffs-effects)

Restituisce un elenco dei buff e debuff attivi del personaggio.

<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](IT-API-UO-GetCliloc)

[Localizzazione](IT-UO-Topic-localization)

Restituisce il testo del tooltip di un oggetto con ObjID come stringa già pronta.

<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](IT-API-UO-GetClilocByID)

[Localizzazione](IT-UO-Topic-localization)

Restituisce una stringa cliloc localizzata al ClilocID specificato.

<a id="api-uo-getcolor"></a>
### [UO.GetColor](IT-API-UO-GetColor)

[Oggetti](IT-UO-Topic-items)

Restituisce il colore (hue) dell'oggetto con ObjID .

<a id="api-uo-getcontent"></a>
### [UO.GetContent](IT-API-UO-GetContent)

[Contenitori](IT-UO-Topic-containers)

Restituisce il contenuto del contenitore con ID come array di voci TContentItemData.

<a id="api-uo-getdex"></a>
### [UO.GetDex](IT-API-UO-GetDex)

[Carattere](IT-UO-Topic-character)

Reads Dexterity from `PlayerMobile`. `UO.GetDex()` is equivalent to reading the active player's value. `UO.GetDex(self)` reads the same value.

<a id="api-uo-getdir"></a>
### [UO.GetDir](IT-API-UO-GetDir)

[Movimento](IT-UO-Topic-movement)

Restituisce un parametro oggetto (personaggio del giocatore per impostazione predefinita) - direzione, da 0 a 7

<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](IT-API-UO-GetEasyUO)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Restituisce il valore della variabile globale EasyUO tramite il suo indice num .

<a id="api-uo-getflags"></a>
### [UO.GetFlags](IT-API-UO-GetFlags)

[Oggetti](IT-UO-Topic-items)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getflying"></a>
### [UO.GetFlying](IT-API-UO-GetFlying)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](IT-API-UO-GetFrozen)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](IT-API-UO-GetGraphic)

[Oggetti](IT-UO-Topic-items)

Restituisce un parametro oggetto (personaggio del giocatore per impostazione predefinita) - tipo di oggetto

<a id="api-uo-getinfo"></a>
### [UO.GetInfo](IT-API-UO-GetInfo)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Nell'implementazione attuale, prende la stringa esatta "carattere" e restituisce il nome del suo carattere. Per qualsiasi altro valore, restituisce la stringa "UNKNOWN". Questo non è un comando della finestra Info, né una query di proprietà arbitraria di uso generale.

<a id="api-uo-getint"></a>
### [UO.GetInt](IT-API-UO-GetInt)

[Carattere](IT-UO-Topic-character)

Reads Intelligence from `PlayerMobile`. `UO.GetInt()` is equivalent to reading the active player's value. `UO.GetInt(self)` reads the same value.

<a id="api-uo-getlocked"></a>
### [UO.GetLocked](IT-API-UO-GetLocked)

[Oggetti](IT-UO-Topic-items)

Legge il flag di paralisi del personaggio caricato: 1 - IsParalyzed è impostato, altrimenti 0. Non controlla le serrature del baule o delle porte.

<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](IT-API-UO-GetMapCell)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getmobile"></a>
### [UO.GetMobile](IT-API-UO-GetMobile)

[Personaggi e creature](IT-UO-Topic-mobiles)

Restituisce dati dettagliati sul cellulare da ID come record TMobileData.

<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](IT-API-UO-GetMobiles)

[Personaggi e creature](IT-UO-Topic-mobiles)

Enumera solo i World.Mobiles caricati; Sono esclusi gli oggetti Item ordinari. I filtri opzionali e l'ordine più vicino vengono applicati dal Search Core condiviso.

<a id="api-uo-getname"></a>
### [UO.GetName](IT-API-UO-GetName)

[Oggetti](IT-UO-Topic-items)

Restituisce il nome dell'oggetto con ObjID .

<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](IT-API-UO-GetParalisa)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](IT-API-UO-GetParalysed)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](IT-API-UO-GetParalyzed)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-getparent"></a>
### [UO.GetParent](IT-API-UO-GetParent)

[Contenitori](IT-UO-Topic-containers)

Restituisce ID del contenitore padre dell'oggetto con ObjID .

<a id="api-uo-getprice"></a>
### [UO.GetPrice](IT-API-UO-GetPrice)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Restituisce il prezzo di un oggetto con ObjID .

<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](IT-API-UO-GetQuantity)

[Oggetti](IT-UO-Topic-items)

Restituisce la dimensione dello stack (conteggio) dell'oggetto con ObjID .

<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](IT-API-UO-GetQuestArrow)

[Missioni e virtù](IT-UO-Topic-quests-virtues)

Returns the quest-arrow state directly as [exists, x, y]. This is the C# adaptation of the historical Pascal var/out point.

<a id="api-uo-getresist"></a>
### [UO.GetResist](IT-API-UO-GetResist)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getrun"></a>
### [UO.GetRun](IT-API-UO-GetRun)

[Movimento](IT-UO-Topic-movement)

Restituisce un parametro dell'oggetto (per impostazione predefinita - il personaggio del giocatore) - se è in esecuzione.

<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](IT-API-UO-GetStatLockState)

[Carattere](IT-UO-Topic-character)

Restituisce lo stato di blocco della caratteristica specificata.

<a id="api-uo-getstr"></a>
### [UO.GetStr](IT-API-UO-GetStr)

[Carattere](IT-UO-Topic-character)

Reads Strength from `PlayerMobile`. `UO.GetStr()` is equivalent to reading the active player's value. `UO.GetStr(self)` reads the same value.

<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](IT-API-UO-GetSurfaceZ)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Restituisce l'altezza media della superficie (Z) delle tessere del paesaggio in un punto della mappa specificato.

<a id="api-uo-gettitle"></a>
### [UO.GetTitle](IT-API-UO-GetTitle)

[Carattere](IT-UO-Topic-character)

Restituisce il titolo (suffisso) di un oggetto o mobile con l'ObjID specificato.

<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](IT-API-UO-GetTooltip)

[Oggetti](IT-UO-Topic-items)

Reads the current Object Property List. If the OPL is not cached yet, C# requests it from the shard and waits up to approximately **200 ms**, polling without blocking the ClassicUO UI thread. If data arrives, the object name and property text are combined into one string.

<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](IT-API-UO-GetTooltipRec)

[Oggetti](IT-UO-Topic-items)

If structured OPL data is not cached, requests it and waits up to approximately **120 ms** without blocking the UI thread.

<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](IT-API-UO-GetUserCodepage)

[Localizzazione](IT-UO-Topic-localization)

Restituisce la codifica CodePage Encoding.Default del runtime .NET corrente. Non si tratta di un cambio di lingua del client o di una promessa di codifica di Windows ANSI; moderno .NET di solito restituisce UTF-8 (65001).

<a id="api-uo-getword"></a>
### [UO.GetWord](IT-API-UO-GetWord)

[File / JSON / Dati](IT-UO-Topic-files-json-data)

Divide una stringa in parole e restituisce la parola con indice DA ZERO. Senza delimitatore vengono utilizzati gli spazi bianchi e le parti vuote vengono rimosse. Un indice irraggiungibile restituisce una stringa vuota.

<a id="api-uo-ground"></a>
### [UO.Ground](IT-API-UO-Ground)

[Contenitori](IT-UO-Topic-containers)

Restituisce un valore speciale che indica il terreno come obiettivo o destinazione nella gestione degli elementi e nei metodi di ricerca.

<a id="api-uo-help"></a>
### [UO.Help](IT-API-UO-Help)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Stampa un suggerimento sull'utilizzo di UO.* e il percorso del Manuale nelle impostazioni di C#. Questo è un suggerimento rapido, non un download di aiuto da Internet.

<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](IT-API-UO-HelpRequest)

[Client UI](IT-UO-Topic-client-ui)

Invia una richiesta al server per visualizzare una finestra di aiuto (simile a premere il pulsante "Help" nel client di gioco).

<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](IT-API-UO-Hex2Int)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](IT-API-UO-HTTP_Body)

[HTTP](IT-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](IT-API-UO-HTTP_Get)

[HTTP](IT-UO-Topic-http)

Performs an HTTP GET. The one-argument form returns/uses the registered text semantics; the LStream overload writes raw response bytes to a supported C# MemoryStream/File target.

<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](IT-API-UO-HTTP_Header)

[HTTP](IT-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](IT-API-UO-HTTP_Post)

[HTTP](IT-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-info"></a>
### [UO.Info](IT-API-UO-Info)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Senza argomento, consente al targeting locale di selezionare un oggetto o un personaggio caricato. Dopo la selezione, si apre la finestra Informazioni oggetto C# e vengono visualizzate le informazioni nel registro. Il modulo Info(serial) visualizza immediatamente il testo sull'oggetto specificato nel registro e non apre l'ispettore. Se la selezione interattiva non è disponibile, il modulo senza argomento utilizza lasttarget. Per le tessere terrestri e statiche utilizzare InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](IT-API-UO-InfoColor)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Registra il colore dell'oggetto in formato esadecimale 0xHHHH. Senza argomenti, viene utilizzato lasttarget; non esiste alcun valore di ritorno.

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](IT-API-UO-Inj2EUO)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Converte 32-bit serial in notazione letterale con base 26 (A=0). Serial=0 dà "A". La funzione inversa è EUO2Inj.

<a id="api-uo-inparty"></a>
### [UO.InParty](IT-API-UO-InParty)

[Gruppo](IT-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-int"></a>
### [UO.Int](IT-API-UO-Int)

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](IT-API-UO-Int2Hex)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](IT-API-UO-InviteToParty)

[Gruppo](IT-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-isfemale"></a>
### [UO.IsFemale](IT-API-UO-IsFemale)

[Carattere](IT-UO-Topic-character)

true se il personaggio o la creatura selezionata ha impostato il flag di genere femminile; altrimenti false.

<a id="api-uo-isflying"></a>
### [UO.IsFlying](IT-API-UO-IsFlying)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](IT-API-UO-IsFrozen)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-ishouse"></a>
### [UO.IsHouse](IT-API-UO-IsHouse)

[Multi e case](IT-UO-Topic-multis-houses)

Restituisce true se l'oggetto specificato è un multi-oggetto (casa, nave o altra struttura multi-tile), false altrimenti.

<a id="api-uo-ismovable"></a>
### [UO.IsMovable](IT-API-UO-IsMovable)

[Oggetti](IT-UO-Topic-items)

Restituisce true se l'oggetto specificato è mobile, altrimenti false .

<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](IT-API-UO-IsParalysed)

[Carattere](IT-UO-Topic-character)

Legge il valore registrato dello stato corrente del carattere/client o del runtime. La tipologia è specificata nella firma; per scrivere utilizzare l'apposito metodo Set se registrato.

<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](IT-API-UO-IsParalyzed)

[Carattere](IT-UO-Topic-character)

true, se il personaggio o la creatura selezionata è paralizzata (congelata); altrimenti false.

<a id="api-uo-isrunning"></a>
### [UO.IsRunning](IT-API-UO-IsRunning)

[Movimento](IT-UO-Topic-movement)

true se il personaggio o la creatura selezionata sta attualmente correndo; altrimenti false.

<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](IT-API-UO-IsYellowHits)

[Carattere](IT-UO-Topic-character)

Restituisce true se il cellulare specificato ha una barra della salute gialla (che indica invulnerabilità o stato speciale), altrimenti false .

<a id="api-uo-keypress"></a>
### [UO.KeyPress](IT-API-UO-KeyPress)

[Mouse e tastiera](IT-UO-Topic-mouse-keyboard)

Emula la sequenza di tasti utilizzando il codice del tasto virtuale di Windows. Il conteggio e il ritardo opzionali specificano il numero di ripetizioni e il ritardo dopo ogni pressione: per impostazione predefinita 1 e 105 ms. Press è un alias di KeyPress. L'input viene ricevuto dalla finestra del sistema operativo attivo; Il comando stesso non attiva il client.

<a id="api-uo-launch"></a>
### [UO.Launch](IT-API-UO-Launch)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Esegue il nome file del programma esterno con il parametro parametri

<a id="api-uo-light"></a>
### [UO.Light](IT-API-UO-Light)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Cambia l'illuminazione nel gioco.

<a id="api-uo-lineid"></a>
### [UO.LineID](IT-API-UO-LineID)

[Journal](IT-UO-Topic-journal)

Restituisce il numero di serie (ID) dell'altoparlante dall'ultima voce di registro trovata.

<a id="api-uo-lineindex"></a>
### [UO.LineIndex](IT-API-UO-LineIndex)

[Journal](IT-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-linename"></a>
### [UO.LineName](IT-API-UO-LineName)

[Journal](IT-UO-Topic-journal)

Restituisce il nome dell'oratore dall'ultima voce di registro trovata.

<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](IT-API-UO-LOSOptions)

[Mondo e geometria](IT-UO-Topic-world-geometry)

`LOSOptions` is no longer a state-only setting. `UO.CheckLOS(...)` consumes the current value on every check. The C# implementation evaluates the currently loaded ClassicUO map, land, static, multi and world-item tile data. Walls and impassable tiles block LOS; RunUO mode also respects `NoShoot`; POL can opt into `NoShoot` and window-through behavior with the flags above.

<a id="api-uo-mfgi"></a>
### [UO.MFGI](IT-API-UO-MFGI)

[Cerca](IT-UO-Topic-search)

Visualizza l'elenco corrente dei serial trovati tramite | nel formato 0xXXXXXXXXX. Non avvia una nuova ricerca.

<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](IT-API-UO-MobileCanBeRenamed)

[Personaggi e creature](IT-UO-Topic-mobiles)

Restituisce true se il cellulare specificato può essere rinominato (ad esempio, animale domestico o follower), altrimenti false .

<a id="api-uo-morph"></a>
### [UO.Morph](IT-API-UO-Morph)

[Client UI](IT-UO-Topic-client-ui)

Cambia il corpo del tuo personaggio nel tipo specificato.

<a id="api-uo-msg"></a>
### [UO.Msg](IT-API-UO-Msg)

[Parlato e chat](IT-UO-Topic-speech-chat)

Invia testo al server.

<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](IT-API-UO-OpenDoor)

[Movimento](IT-UO-Topic-movement)

Invia una richiesta al server per aprire la porta al personaggio.

<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](IT-API-UO-Paralyzed)

[Carattere](IT-UO-Topic-character)

Restituisce true se il proprio personaggio è attualmente paralizzato (congelato), false altrimenti.

<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](IT-API-UO-PartyAcceptInvite)

[Gruppo](IT-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](IT-API-UO-PartyCanLootMe)

[Gruppo](IT-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](IT-API-UO-PartyDeclineInvite)

[Gruppo](IT-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](IT-API-UO-PartyLeave)

[Gruppo](IT-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-picking"></a>
### [UO.Picking](IT-API-UO-Picking)

[Oggetti](IT-UO-Topic-items)

Restituisce 1 se il cursore del client tiene un elemento selezionato, 0 altrimenti. Questo è lo stato dell'operazione di trasferimento, non lo stato della destinazione.

<a id="api-uo-playwav"></a>
### [UO.PlayWav](IT-API-UO-PlayWav)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Riproduce il file WAV in modo asincrono.

<a id="api-uo-predictedx"></a>
### [UO.PredictedX](IT-API-UO-PredictedX)

[Movimento](IT-UO-Topic-movement)

Restituisce la coordinata X prevista di un carattere in base al percorso di movimento corrente.

<a id="api-uo-predictedy"></a>
### [UO.PredictedY](IT-API-UO-PredictedY)

[Movimento](IT-UO-Topic-movement)

Restituisce la coordinata Y prevista di un carattere in base al percorso di movimento corrente.

<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](IT-API-UO-PredictedZ)

[Movimento](IT-UO-Topic-movement)

Restituisce la coordinata Z prevista (altezza) di un carattere in base al percorso di movimento corrente.

<a id="api-uo-press"></a>
### [UO.Press](IT-API-UO-Press)

[Mouse e tastiera](IT-UO-Topic-mouse-keyboard)

Emula la sequenza di tasti utilizzando il codice del tasto virtuale di Windows. Il conteggio e il ritardo opzionali specificano il numero di ripetizioni e il ritardo dopo ogni pressione: per impostazione predefinita 1 e 105 ms. Press è un alias di KeyPress. L'input viene ricevuto dalla finestra del sistema operativo attivo; Il comando stesso non attiva il client.

<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](IT-API-UO-ProxyIP)

[Proxy](IT-UO-Topic-proxy)

Reports proxy state only. It deliberately does **not** return the game-server IP as a fake proxy address.

<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](IT-API-UO-ProxyPort)

[Proxy](IT-UO-Topic-proxy)

Reports proxy state only and does not mirror the game-server port.

<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](IT-API-UO-QuestRequest)

[Missioni e virtù](IT-UO-Topic-quests-virtues)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-random"></a>
### [UO.Random](IT-API-UO-Random)

[File / JSON / Dati](IT-UO-Topic-files-json-data)

Restituisce un numero intero casuale nell'intervallo 0..maxnumber

<a id="api-uo-rename"></a>
### [UO.Rename](IT-API-UO-Rename)

[Personaggi e creature](IT-UO-Topic-mobiles)

Invia una richiesta per rinominare il personaggio mobile in newName. Il server decide se è consentita la ridenominazione. Il comando non restituisce nulla.

<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](IT-API-UO-RenameMobile)

[Personaggi e creature](IT-UO-Topic-mobiles)

Invia una richiesta al server per rinominare il cellulare specificato.

<a id="api-uo-requeststats"></a>
### [UO.RequestStats](IT-API-UO-RequestStats)

[Carattere](IT-UO-Topic-character)

Invia un pacchetto di richiesta di stato al server per il cellulare specificato.

<a id="api-uo-resend"></a>
### [UO.Resend](IT-API-UO-Resend)

[Cliente e connessione](IT-UO-Topic-client-connection)

Aggiorna almeno le coordinate esatte del personaggio, e su molti frammenti anche gli oggetti circostanti.

<a id="api-uo-salute"></a>
### [UO.Salute](IT-API-UO-Salute)

[Parlato e chat](IT-UO-Topic-speech-chat)

Esegue un'animazione (emozione) di fuochi d'artificio per il personaggio.

<a id="api-uo-scanint"></a>
### [UO.ScanInt](IT-API-UO-ScanInt)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-set"></a>
### [UO.Set](IT-API-UO-Set)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

In questa implementazione, vengono modificate solo tre impostazioni denominate: finddistance (distanza di ricerca), grabdelay (ritardo di trasferimento in ms), equipfordress (modalità attrezzatura quando Dress). I nomi vengono confrontati senza distinzione tra maiuscole e minuscole. Gli sovraccarichi numerici e di stringa utilizzano lo stesso percorso; la stringa supporta 0x/0X, il numero non valido diventa 0. Un nome sconosciuto non modifica le impostazioni e non causa errori. Questo non è un setter universale di tutti i valori di runtime 310.

<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](IT-API-UO-SetARExtParams)

[Carattere](IT-UO-Topic-character)

The values are no longer stored as inert runtime-only strings. C# passes them into the actual ClassicUO reconnect selection pipeline:

<a id="api-uo-setarm"></a>
### [UO.SetArm](IT-API-UO-SetArm)

[Carattere](IT-UO-Topic-character)

Ricorda l'arma equipaggiata sul personaggio con il nome impostato Name.

<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](IT-API-UO-SetAutoBuyDelay)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Imposta il ritardo (in millisecondi) tra gli acquisti automatici attivati ​​da AutoBuy / AutoBuyEx .

<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](IT-API-UO-SetAutoSellDelay)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Imposta il ritardo (in millisecondi) tra le vendite automatiche attivate da AutoSell .

<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](IT-API-UO-SetBadLocation)

[Cerca](IT-UO-Topic-search)

Contrassegna una tessera della mappa come impraticabile per il sistema di ricerca del percorso.

<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](IT-API-UO-SetCatchBag)

[Contenitori](IT-UO-Topic-containers)

Designa un contenitore come "sacco di raccolta": tutti gli oggetti ricevuti dal personaggio (bottino, scambio, ecc.) vengono automaticamente spostati in questo contenitore.

<a id="api-uo-setdefault"></a>
### [UO.SetDefault](IT-API-UO-SetDefault)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Il comando viene utilizzato per impostare la runa predefinita nel runbook standard.

<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](IT-API-UO-SetEasyUO)

[Profili e configurazione](IT-UO-Topic-profiles-configuration)

Scrive il valore nel registro generale di EasyUO (solo Windows).

<a id="api-uo-setevent"></a>
### [UO.SetEvent](IT-API-UO-SetEvent)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Registers or removes a legacy C# event handler. Registration captures the current state and does **not** execute the handler immediately. Supported live events are `SeeNewPlayer`, `Death`, `ChangeHitPoints`, `ChangeMana`, and `ChangeStamina`; they are evaluated while the script yields through `UO.Wait`. `repeat=false/0` is one-shot and is automatically disabled after the first matching transition; `repeat=true/1` remains armed. For historical compatibility, a non-numeric third argument such as `'exec OnChange'` is treated as the handler name and enables repeating mode.

<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](IT-API-UO-SetEventProc)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Registers a repeating handler through the same live-state event engine as `UO.SetEvent`. `Procname=''` unregisters the event. Registration does not execute the handler immediately; the handler is evaluated on subsequent `UO.Wait` yields when the documented event transition occurs.

<a id="api-uo-setrec"></a>
### [UO.SetRec](IT-API-UO-SetRec)

[Registra/Riproduci](IT-UO-Topic-record-playback)

`UO.SetRec()` is the one-shot recorder. It clears the previous recording, arms capture, then lets the next compatible legacy `UO.*` command execute normally while storing the command name together with its typed arguments. The recorder disarms immediately after that one capture; `UO.UseRec()` replays the saved action.

<a id="api-uo-setseason"></a>
### [UO.SetSeason](IT-API-UO-SetSeason)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Imposta la stagione in base a season_num: 0 - default (attuale) 1 - primavera 2 - estate 3 - autunno 4 - inverno 5 - desolazione (siccità)

<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](IT-API-UO-SetShowZ)

[Client UI](IT-UO-Topic-client-ui)

Salva il flag locale showZ (0/1). Questo flag non è collegato al rendering: il comando in sé non include la visualizzazione dell'altezza. Non dovrebbe essere descritto come un interruttore attivo UI.

<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](IT-API-UO-SetSilentMode)

[Client UI](IT-UO-Topic-client-ui)

Controls automatic diagnostic output to the Info Window. When silent mode is disabled (`false`), Gump description/query helpers may both return their data and mirror the lines into the Info Window. When silent mode is enabled (`true`), those helpers return data without automatic Info Window output.

<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](IT-API-UO-SetStatLockState)

[Carattere](IT-UO-Topic-character)

Invia una richiesta al server per modificare lo stato di blocco delle caratteristiche di un personaggio.

<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](IT-API-UO-SetStatState)

[Carattere](IT-UO-Topic-character)

Alias ​​​​per SetStatLockState .

<a id="api-uo-shardname"></a>
### [UO.ShardName](IT-API-UO-ShardName)

[Cliente e connessione](IT-UO-Topic-client-connection)

Restituisce il nome del frammento a cui il personaggio è attualmente connesso (o è stato connesso l'ultima volta).

<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](IT-API-UO-ShutdownWindows)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Un nome compatibile registrato a cui è esplicitamente vietata l'esecuzione in ClassicUO: genera NativeSubrutineException. Windows non si spegne. Non utilizzare come comando di arresto del sistema funzionante.

<a id="api-uo-snap"></a>
### [UO.Snap](IT-API-UO-Snap)

[Client UI](IT-UO-Topic-client-ui)

Salva uno snapshot del client tramite TakeScreenshot. Senza argomenti, vengono selezionati il ​​nome standard, qualità=100 e includeUi=1. la qualità è limitata a 1–100; includeUi determina se l'interfaccia è abilitata. Restituisce il risultato di un'operazione di salvataggio del client.

<a id="api-uo-snoop"></a>
### [UO.Snoop](IT-API-UO-Snoop)

[Abilità](IT-UO-Topic-skills)

Apre un contenitore vuoto, simile a Oggetto, o mostrato dal mirino se i parametri non sono specificati.

<a id="api-uo-sound"></a>
### [UO.Sound](IT-API-UO-Sound)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Riproduce l'audio del gioco in base al numero snd.

<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](IT-API-UO-StealthCnt)

[Abilità](IT-UO-Topic-skills)

Restituisce il numero di passi effettuati dal personaggio in modalità Stealth.

<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](IT-API-UO-ClientInfo)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Returns information about the actual product version and embedded ClassicUO / BadNewbie / C# IDE runtime as `[productName, productVersion, clientPath]`. The version is sourced from the current C# IDE product version instead of the old hard-coded compatibility value `1.0`.

<a id="api-uo-Convert.ToString"></a>
### UO.Str

[Carattere](IT-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](IT-API-UO-TicksAnim)

[Sound & Visual Environment](IT-UO-Topic-sound-visual-environment)

Restituisce l'etichetta memorizzata Timer in decimi di secondo. In questa implementazione viene aggiornato, in particolare, quando il test Move() ha esito positivo. Questo non è un contatore di fotogrammi di animazione separato.

<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](IT-API-UO-TicksUse)

[Oggetti](IT-UO-Topic-items)

Restituisce l'etichetta memorizzata UO.Timer per l'applicazione dell'oggetto. L'unità è un decimo di secondo.

<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](IT-API-UO-ToggleFly)

[Carattere](IT-UO-Topic-character)

Cambia la modalità di volo del personaggio Gargoyle.

<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](IT-API-UO-UnsetArm)

[Carattere](IT-UO-Topic-character)

Rimuove dalla memoria il set di armi memorizzato Name.

<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](IT-API-UO-UnsetCatchBag)

[Contenitori](IT-UO-Topic-containers)

Reimposta l'attuale "sacchetto di raccolta".

<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](IT-API-UO-UseFromGround)

[Oggetti](IT-UO-Topic-items)

Cerca un oggetto del tipo e del colore specificati sul terreno, quindi lo usa (double-clic).

<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](IT-API-UO-UseOtherPaperdollScroll)

[Carattere](IT-UO-Topic-character)

Apre la pergamena dello stato del personaggio (Stato del personaggio, dalla finestra Paperdoll) per il cellulare specificato.

<a id="api-uo-useproxy"></a>
### [UO.UseProxy](IT-API-UO-UseProxy)

[Proxy](IT-UO-Topic-proxy)

Compatibility query for proxy mode. The current ClassicUO/C# embedded runtime does not expose a separate proxy transport, so this returns `0` rather than pretending the normal game connection is a proxy.

<a id="api-uo-userec"></a>
### [UO.UseRec](IT-API-UO-UseRec)

[Registra/Riproduci](IT-UO-Topic-record-playback)

Replays the command and typed arguments stored by the `UO.SetRec()` recorder through the same legacy compatibility dispatcher. Replay does not consume the recording, so the same action can be executed repeatedly. If no valid recording exists, `UO.UseRec()` performs no action and reports the missing recording in a connected client.

<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](IT-API-UO-UseSelfPaperdollScroll)

[Carattere](IT-UO-Topic-character)

Apre lo scroller dello stato del personaggio (dalla finestra Paperdoll) per il personaggio corrente.

<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](IT-API-UO-UseVirtue)

[Missioni e virtù](IT-UO-Topic-quests-virtues)

Attiva la virtù specificata.

<a id="api-uo-version"></a>
### [UO.Version](IT-API-UO-Version)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Prints the real C# product version from the active ClassicUO / BadNewbie / C# IDE client. The value is sourced from the live product-version bridge and is not a hard-coded compatibility placeholder.
