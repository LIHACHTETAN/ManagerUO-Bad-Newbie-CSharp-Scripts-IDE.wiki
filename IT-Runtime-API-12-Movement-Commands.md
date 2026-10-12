[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# Runtime API — Comandi di movimento

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-addstep"></a>
### [UO.AddStep](IT-UO-Topic-movement#uo-addstep)

[Movimento](IT-UO-Topic-movement)

Aggiunge i valori passati all'elenco di compatibilità con lo stesso nome per il runtime corrente. Gli elementi vengono serializzati tramite |; Questa è una modifica alla lista locale, non un'azione di gioco indipendente.

<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](IT-UO-Topic-movement#uo-cancelmove)

[Movimento](IT-UO-Topic-movement)

Impedisce ulteriori spostamenti attraverso lo script manager. CancelMove chiama lo stesso percorso di MoveOff. Per i successivi comandi di spostamento, la risoluzione può essere ripristinata con MoveOn().

<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](IT-UO-Topic-movement#uo-fixwalk)

[Movimento](IT-UO-Topic-movement)

Comando obsoleto per correggere un altro client nativo. In ClassicUO stampa solo un messaggio che tale patch non è richiesta. Non altera il movimento, la parola o i contenitori.

<a id="api-uo-getdirection"></a>
### [UO.GetDirection](IT-UO-Topic-movement#uo-getdirection)

[Movimento](IT-UO-Topic-movement)

Restituisce la direzione (0–7) in cui è rivolto il cellulare con ObjID.

<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](IT-UO-Topic-world-geometry#uo-getnextstepz)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Calcola il livello Z previsto per il passaggio successivo da (CurrX, CurrY) nella direzione (DestX, DestY) nel mondo WorldNum, iniziando da CurrZ.

<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](IT-UO-Topic-movement#uo-getwalkmounttimer)

[Movimento](IT-UO-Topic-movement)

Restituisce il ritardo di camminata corrente (in millisecondi) utilizzato quando il personaggio è in sella e cammina.

<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](IT-UO-Topic-movement#uo-getwalkunmounttimer)

[Movimento](IT-UO-Topic-movement)

Restituisce il ritardo di camminata corrente (in millisecondi) utilizzato quando il personaggio sta camminando.

<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](IT-UO-Topic-movement#uo-laststepquseddoor)

[Movimento](IT-UO-Topic-movement)

When `moveOpenDoor` is enabled, `StepQ` now probes the actual ClassicUO door in the step direction and updates this state automatically before queuing the step. If no represented door is found, the normal OpenDoor fallback is still attempted but the automatic recognized-door flag remains `0`.

<a id="api-uo-massmove"></a>
### [UO.MassMove](IT-UO-Topic-items#uo-massmove)

[Oggetti](IT-UO-Topic-items)

Consente di duplicare il movimento di un elemento di riferimento con molti dello stesso tipo.

<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](IT-UO-Topic-shops-vendors#uo-masspricemove)

[Negozi e venditori](IT-UO-Topic-shops-vendors)

Per i frammenti in cui il prezzo di un oggetto viene impostato nel momento in cui l'oggetto viene messo nella borsa del venditore (ad esempio, AoP, Wolfpack), puoi utilizzare il comando MassPriceMove per impostare il prezzo per un gran numero di articoli identici.

<a id="api-uo-move"></a>
### [UO.Move](IT-UO-Topic-movement#uo-move)

[Movimento](IT-UO-Topic-movement)

Restituisce lo stato di movimento attuale tramite IsMoving: 1 - il personaggio si sta muovendo, 0 - non si sta muovendo. Non accetta le coordinate e non avvia la ricerca del percorso. Se il risultato è diverso da zero, aggiorna TicksAnim. Per spostarti verso un punto, usa MoveXY, NewMoveXY o MoveXYZ.

<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](IT-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

[Movimento](IT-UO-Topic-movement)

The getter returns the current flag; the setter stores true/false. The Pathfinder applies it separately from moveThroughCorner when both orthogonal side cells of a diagonal are blocked.

<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](IT-UO-Topic-boats#uo-moveboat)

[Barche](IT-UO-Topic-boats)

Controlla la barca pilotata dal personaggio attraverso il controllo batch HS (lo stesso meccanismo del controllo tramite mouse nel client ufficiale; batch 0xBF, sottocomando 0x33).

<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](IT-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

[Movimento](IT-UO-Topic-movement)

The getter returns the current bool state; the setter normalizes to 0/1. When true, the wrapper and Pathfinder abort on disconnect. When false, out-of-game processing pauses without clearing the route, allowing later continuation after reconnection if the surrounding caller remains active.

<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](IT-UO-Topic-movement-Part-2#uo-moveheuristicmult)

[Movimento](IT-UO-Topic-movement)

The getter returns the configured non-negative weight; the setter clamps negative input to 0. MoveTo applies max(1,value). Optimized=true uses that weight in the A* remaining-distance cost; Optimized=false forces an effective value of 1 for that request.

<a id="api-uo-moveitem"></a>
### [UO.MoveItem](IT-UO-Topic-items-Part-2#uo-moveitem)

[Oggetti](IT-UO-Topic-items)

Sposta un oggetto nel contenitore specificato o a terra.

<a id="api-uo-moveitems"></a>
### [UO.MoveItems](IT-UO-Topic-items-Part-2#uo-moveitems)

[Oggetti](IT-UO-Topic-items)

Sposta tutti gli elementi del tipo e del colore specificati dal contenitore di origine al contenitore di destinazione.

<a id="api-uo-moveoff"></a>
### [UO.MoveOff](IT-UO-Topic-movement#uo-moveoff)

[Movimento](IT-UO-Topic-movement)

Impedisce ulteriori spostamenti attraverso lo script manager. CancelMove chiama lo stesso percorso di MoveOff. Per i successivi comandi di spostamento, la risoluzione può essere ripristinata con MoveOn().

<a id="api-uo-moveon"></a>
### [UO.MoveOn](IT-UO-Topic-movement#uo-moveon)

[Movimento](IT-UO-Topic-movement)

Consente lo spostamento attraverso il gestore degli script del client. Non imposta un percorso e non invia il personaggio a un punto.

<a id="api-uo-moverstop"></a>
### [UO.MoverStop](IT-UO-Topic-movement#uo-moverstop)

[Movimento](IT-UO-Topic-movement)

Interrompe la ricerca del percorso/movimento del client corrente attraverso StopMoving. Non fissa un nuovo obiettivo.

<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](IT-UO-Topic-movement-Part-2#uo-moveturncost)

[Movimento](IT-UO-Topic-movement)

The getter returns the stored non-negative cost; the setter clamps negative input to 0. Scripted A* adds this cost whenever a candidate route changes direction after the first step, preferring straighter routes as the value grows.

<a id="api-uo-movexy"></a>
### [UO.MoveXY](IT-UO-Topic-movement#uo-movexy)

[Movimento](IT-UO-Topic-movement)

Sposta il personaggio su Xdst,Ydst con l'altezza corrente e la tolleranza di precisione. Restituisce 1 solo quando viene raggiunta la tolleranza finale, altrimenti 0. Ottimizzato include il controllo delle quattro celle successive del percorso; senza di esso, viene controllato quello più vicino. Un A* precalcolato viene utilizzato con la riprogrammazione quando gli ostacoli cambiano. La precisione è limitata a 0–20 celle, Running viene convertito in un valore booleano. Questo è un meccanismo separato dai cursori di scansione manuale del mouse.

<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](IT-UO-Topic-movement#uo-movexyz)

[Movimento](IT-UO-Topic-movement)

Si sposta su un punto 3D x,y,z. accuracyXY — tolleranza orizzontale (0–20), accuracyZ — tolleranza verticale (0–255), esecuzione — modalità di esecuzione. Restituisce 1 solo se vengono raggiunte entrambe le tolleranze. Nelle forme estese, il timeout è specificato in ms, maxSteps limita il numero di passaggi; 0 significa nessuna restrizione aggiuntiva. I avoidMobiles/openDoors omessi vengono ereditati dal runtime.

<a id="api-uo-pmove"></a>
### [UO.PMove](IT-UO-Topic-movement-Part-2#uo-pmove)

[Movimento](IT-UO-Topic-movement)

Movimento sequenziale legacy verso x,y: sceglie la direzione, fa un passo e attende 75 ms, ripetendo fino al raggiungimento del punto o 30 secondi. Non utilizza A* completo. La forma a tre argomenti accetta z, ma l'attuale implementazione non la utilizza. Per tenere conto di altezze e ostacoli, utilizzare MoveXYZ.

<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](IT-UO-Topic-movement-Part-2#uo-predicteddirection)

[Movimento](IT-UO-Topic-movement)

Restituisce la direzione prevista del personaggio in base al percorso di movimento corrente.

<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](IT-UO-Topic-character-Part-4#uo-removeearrings)

[Carattere](IT-UO-Topic-character)

Togli gli orecchini

<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](IT-UO-Topic-client-ui#uo-removefigure)

[Client UI](IT-UO-Topic-client-ui)

Removes the corresponding client-side overlay from `WorldMapGump` and from C# runtime figure state.

<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](IT-UO-Topic-party#uo-removefromparty)

[Gruppo](IT-UO-Topic-party)

Invia una richiesta per escludere il cellulare specificato dal gruppo (parte).

<a id="api-uo-removehat"></a>
### [UO.RemoveHat](IT-UO-Topic-character-Part-4#uo-removehat)

[Carattere](IT-UO-Topic-character)

Rimuove un oggetto dal livello Cappello tramite Unequip. Il risultato dipende dalla disponibilità dell'elemento e dall'autorizzazione del server dell'operazione.

<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](IT-UO-Topic-character-Part-4#uo-removeneckless)

[Carattere](IT-UO-Topic-character)

Rimuovi la collana

<a id="api-uo-removering"></a>
### [UO.RemoveRing](IT-UO-Topic-character-Part-4#uo-removering)

[Carattere](IT-UO-Topic-character)

Rimuove un oggetto dal livello Anello tramite Unequip.

<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](IT-UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Rimuove un oggetto statico personalizzato in base al relativo ID dai dati della mappa locale.

<a id="api-uo-specmove"></a>
### [UO.Specmove](IT-UO-Topic-combat#uo-specmove)

[Combattimento](IT-UO-Topic-combat)

Invia un passo: direzione normalizzata da AND 7, la corsa opzionale abilita la corsa. Questo non sta costruendo un percorso verso le coordinate.

<a id="api-uo-step"></a>
### [UO.Step](IT-UO-Topic-movement-Part-2#uo-step)

[Movimento](IT-UO-Topic-movement)

Queues the movement request and waits for the ACK/DENY associated with that exact sequence, returning the runtime movement result code.

<a id="api-uo-stepq"></a>
### [UO.StepQ](IT-UO-Topic-movement-Part-2#uo-stepq)

[Movimento](IT-UO-Topic-movement)

Queues one movement request through PlayerMobile.Walker and returns the real walk sequence/request identifier without waiting for acknowledgement.

<a id="api-uo-stopboat"></a>
### [UO.StopBoat](IT-UO-Topic-boats#uo-stopboat)

[Barche](IT-UO-Topic-boats)

Ferma la barca che il personaggio sta guidando.
