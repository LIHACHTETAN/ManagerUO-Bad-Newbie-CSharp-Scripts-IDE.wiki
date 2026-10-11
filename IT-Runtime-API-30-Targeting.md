[Українська](Runtime-API-30-Targeting) · [Русский](RU-Runtime-API-30-Targeting) · [English](EN-Runtime-API-30-Targeting) · [Deutsch](DE-Runtime-API-30-Targeting) · [Français](FR-Runtime-API-30-Targeting) · [Italiano](IT-Runtime-API-30-Targeting) · [Español](ES-Runtime-API-30-Targeting) · [繁體中文](ZH-TW-Runtime-API-30-Targeting) · [日本語](JA-Runtime-API-30-Targeting) · [한국어](KO-Runtime-API-30-Targeting)

# Runtime API — Target e intero

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-canceltarget"></a>
### [UO.CancelTarget](IT-UO-Topic-targeting#uo-canceltarget)

[Targeting](IT-UO-Topic-targeting)

Sostituisce il cursore di destinazione corrente se è attivo.

<a id="api-uo-cancelwaittarget"></a>
### [UO.CancelWaitTarget](IT-UO-Topic-targeting#uo-cancelwaittarget)

[Targeting](IT-UO-Topic-targeting)

Annulla la trappola del target corrente (impostata tramite WaitTargetObject, WaitTargetXYZ, WaitTargetTile, ecc.)

<a id="api-uo-clientrequestobjecttarget"></a>
### [UO.ClientRequestObjectTarget](IT-UO-Topic-targeting#uo-clientrequestobjecttarget)

[Targeting](IT-UO-Topic-targeting)

Apre il mirino di selezione dell'elemento/personaggio locale dell'utente. Reimposta la risposta precedente. Questa non è un'aspettativa del mirino del server o un bersaglio automatico. Leggi il risultato attraverso ClientTargetResponse dopo ClientTargetResponsePresent/WaitForClientTargetResponse. La scelta del terreno non è presa come oggetto; la richiamata obsoleta della richiesta precedente viene ignorata.

<a id="api-uo-clientrequesttiletarget"></a>
### [UO.ClientRequestTileTarget](IT-UO-Topic-targeting#uo-clientrequesttiletarget)

[Targeting](IT-UO-Topic-targeting)

Apre la vista locale dell'utente, che consente la selezione di tessere e oggetti. La risposta si prende tramite ClientTargetResponse; la nuova richiesta reimposta la vecchia risposta.

<a id="api-uo-clienttargetresponse"></a>
### [UO.ClientTargetResponse](IT-UO-Topic-targeting#uo-clienttargetresponse)

[Targeting](IT-UO-Topic-targeting)

Restituisce una copia dell'array [serial, graphic, x, y, z]. Per terra/statico, serial è uguale a 0. Prima della risposta, in caso di cancellazione o selezione inappropriata, l'array è vuoto. Controlla prima la sua lunghezza; il fatto che sia stata completata una selezione non garantisce cinque elementi.

<a id="api-uo-clienttargetresponsepresent"></a>
### [UO.ClientTargetResponsePresent](IT-UO-Topic-targeting#uo-clienttargetresponsepresent)

[Targeting](IT-UO-Topic-targeting)

Restituisce 1 se la richiamata dell'ultima selezione dell'utente è già stata completata, altrimenti 0. Il completamento può significare la cancellazione; controlla la lunghezza di ClientTargetResponse() separatamente.

<a id="api-uo-iswaittargetactive"></a>
### [UO.IsWaitTargetActive](IT-UO-Topic-targeting#uo-iswaittargetactive)

[Targeting](IT-UO-Topic-targeting)

Restituisce true se la trappola del bersaglio è attualmente armata, ovvero una chiamata precedente WaitTargetObject, WaitTargetSelf, WaitTargetLast, WaitTargetTile, WaitTargetXYZ, WaitTargetType o WaitTargetGround ha messo in coda una risposta al bersaglio, che non ha ancora funzionato.

<a id="api-uo-target"></a>
### [UO.Target](IT-UO-Topic-targeting#uo-target)

[Targeting](IT-UO-Topic-targeting)

Overload diversi eseguono operazioni diverse. Target() cancella il target corrente/preparato. Target(object) queues the object like WaitTargetObject. Target(targetKey,target) invia una risposta di protocollo con un ID target esplicito; target can be serial, a named object, or the string 'lasttile'. I sette argomenti specificano targetKey, oggetto, targetType, graphic/type, x,y,z; targetType=0 — oggetto, 1 — cella. Per uno script normale, sono preferiti WaitTargetObject/WaitTargetTile: targetKey per un modulo di basso livello deve corrispondere alla richiesta del server.

<a id="api-uo-targetbyresource"></a>
### [UO.TargetByResource](IT-UO-Topic-targeting#uo-targetbyresource)

[Targeting](IT-UO-Topic-targeting)

Invia un pacchetto "destinazione per risorsa" al server, indirizzando l'oggetto specificato con il tipo di risorsa.

<a id="api-uo-targetid"></a>
### [UO.TargetID](IT-UO-Topic-targeting#uo-targetid)

[Targeting](IT-UO-Topic-targeting)

Restituisce ID del cursore di destinazione corrente.

<a id="api-uo-targeting"></a>
### [UO.Targeting](IT-UO-Topic-targeting#uo-targeting)

[Targeting](IT-UO-Topic-targeting)

Restituisce 1 se il motore di targeting server/client TargetManager è attualmente attivo, 0 altrimenti. Il controllo non seleziona una destinazione né accoda una risposta.

<a id="api-uo-targetpresent"></a>
### [UO.TargetPresent](IT-UO-Topic-targeting#uo-targetpresent)

[Targeting](IT-UO-Topic-targeting)

Restituisce 1 se il motore di targeting server/client TargetManager è attualmente attivo, 0 altrimenti. Il controllo non seleziona una destinazione né accoda una risposta.

<a id="api-uo-targettoobject"></a>
### [UO.TargetToObject](IT-UO-Topic-targeting#uo-targettoobject)

[Targeting](IT-UO-Topic-targeting)

In questa build, chiama WaitTargetObject e inserisce serial nella coda di risposta. Pertanto, il team può preparare una risposta anche prima che appaia la vista del server. Non esiste alcun valore restituito; l'invio di una risposta non garantisce il successo dell'azione del server.

<a id="api-uo-targettotile"></a>
### [UO.TargetToTile](IT-UO-Topic-targeting#uo-targettotile)

[Targeting](IT-UO-Topic-targeting)

Mette la risposta type,x,y,z nella coda del server di destinazione tramite WaitTargetTile. Il nome TargetToTile non significa necessariamente una risposta immediata: se non si vede ancora, la risposta rimane preparata.

<a id="api-uo-targettoxyz"></a>
### [UO.TargetToXYZ](IT-UO-Topic-targeting#uo-targettoxyz)

[Targeting](IT-UO-Topic-targeting)

Inserisce le coordinate x,y,z nella coda di risposta al server con graphic/type=0. Vengono utilizzate le coordinate della mappa di gioco, non i pixel dello schermo.

<a id="api-uo-tickstarget"></a>
### [UO.TicksTarget](IT-UO-Topic-targeting#uo-tickstarget)

[Targeting](IT-UO-Topic-targeting)

Restituisce il valore salvato di UO.Timer al momento della preparazione del target nei comandi corrispondenti. L'unità è un decimo di secondo; non è uno spettacolo ID.

<a id="api-uo-waitforclienttargetresponse"></a>
### [UO.WaitForClientTargetResponse](IT-UO-Topic-targeting#uo-waitforclienttargetresponse)

[Targeting](IT-UO-Topic-targeting)

Attende che l'utente completi l'ultima selezione locale: 1 - richiamata ricevuta, 0 - timeout. Parametro in millisecondi, passo di polling non superiore a 25 ms. L'annullamento termina anche la richiesta, quindi controlla l'array ClientTargetResponse().

<a id="api-uo-waitfortarget"></a>
### [UO.WaitForTarget](IT-UO-Topic-targeting#uo-waitfortarget)

[Targeting](IT-UO-Topic-targeting)

Non attende più del numero specificato di millisecondi affinché venga visualizzato il mirino del server. Restituisce 1 se l'ambito è presente e 0 se il tempo è scaduto. Timeout zero o negativo significa controllare senza una lunga attesa. Il periodo di polling in questa build non è superiore a 25 ms; la dichiarazione del vecchio riferimento su 100 ms non si applica qui. Non seleziona un oggetto né imposta un target automatico. Viene controllato il generale TargetManager: anche il cursore di selezione locale attivo può influenzare il risultato. Non utilizzare ClientRequestObjectTarget come modo per attendere una richiesta del server.

<a id="api-uo-waittarget"></a>
### [UO.WaitTarget](IT-UO-Topic-targeting#uo-waittarget)

[Targeting](IT-UO-Topic-targeting)

Selezione automatica compatta del target. L'oggetto specifico serial/named viene messo in coda direttamente. I valori 0 e -1 consentono la ricerca per caratteri/elementi caricati con i filtri type, colore, distanza, notorietà, più vicino e maxZ; Ignore viene preso in considerazione. Se non c'è corrispondenza, il bersaglio preparato viene cancellato. La squadra non inizia a lanciare o utilizzare l'oggetto.

<a id="api-uo-waittargetground"></a>
### [UO.WaitTargetGround](IT-UO-Topic-targeting#uo-waittargetground)

[Targeting](IT-UO-Topic-targeting)

Cerca un oggetto caricato a terra in base alla grafica e al colore opzionale, quindi lo posiziona serial nella coda di destinazione. Questa è la ricerca di un elemento, non di un riquadro della mappa statica. Se non viene prodotto alcun risultato, annulla la successiva risposta automatica.

<a id="api-uo-waittargetlast"></a>
### [UO.WaitTargetLast](IT-UO-Topic-targeting#uo-waittargetlast)

[Targeting](IT-UO-Topic-targeting)

Inserisce lasttarget nella coda di risposta al server di destinazione. Assicurati che l'ultimo target sia ancora valido.

<a id="api-uo-waittargetobject"></a>
### [UO.WaitTargetObject](IT-UO-Topic-targeting#uo-waittargetobject)

[Targeting](IT-UO-Topic-targeting)

Inserisce serial nella coda di risposta al server di destinazione. Se la vista è già disponibile, il gestore può rispondere immediatamente; altrimenti il ​​bersaglio attende la vista successiva. Due argomenti specificano una sequenza di due oggetti. Questo comando non attiva l'azione stessa (lancio, utilizzo di uno strumento o abilità). Il formato stringa risolve oggetti con nome, come self e lasttarget.

<a id="api-uo-waittargetobjecttype"></a>
### [UO.WaitTargetObjectType](IT-UO-Topic-targeting#uo-waittargetobjecttype)

[Targeting](IT-UO-Topic-targeting)

Prepara una sequenza di due bersagli: un ID oggetto specificato esplicitamente e un oggetto grafico type/colore trovato sul terreno. Se uno degli oggetti non viene trovato, il successivo target automatico viene annullato.

<a id="api-uo-waittargetself"></a>
### [UO.WaitTargetSelf](IT-UO-Topic-targeting#uo-waittargetself)

[Targeting](IT-UO-Topic-targeting)

Posiziona il carattere corrente nella coda di risposta per il mirino del server. Equivalente a WaitTargetObject("self").

<a id="api-uo-waittargettile"></a>
### [UO.WaitTargetTile](IT-UO-Topic-targeting#uo-waittargettile)

[Targeting](IT-UO-Topic-targeting)

Inserisce le coordinate del riquadro nella coda di risposta per la destinazione del server. La forma ad un argomento accetta solo la stringa 'lasttile'. Se manca l'ultimo riquadro, la successiva risposta automatica viene annullata. La forma x,y,z utilizza graphic/type=0; la forma type,x,y,z consente di specificare la grafica. Utilizza coordinate cartografiche valide e altitudine; Questo non è un comando di selezione del terreno del mouse.

<a id="api-uo-waittargettype"></a>
### [UO.WaitTargetType](IT-UO-Topic-targeting#uo-waittargettype)

[Targeting](IT-UO-Topic-targeting)

Cerca nello zaino un oggetto con l'immagine specificata, incluso il contenuto caricato dei sottocontenitori, e inserisce il serial trovato nella coda di destinazione. Il colore omesso è -1 (qualsiasi colore). Se manca un articolo lo segnala e annulla la successiva risposta automatica.
