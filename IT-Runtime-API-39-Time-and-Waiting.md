[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# Runtime API - Tempo e attesa

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](IT-UO-Topic-magic#uo-addrecall)

[Magia](IT-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-callsub"></a>
### [UO.CallSub](IT-UO-Topic-scripts-runtime#uo-callsub)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Avvia il delegato C# precedentemente registrato nell'esecuzione corrente tramite RegisterRoutine(nome, gestore). La chiamata restituisce il controllo prima che l'aiutante completi; Un'attività registrata non può essere imposta su se stessa.


<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](IT-UO-Topic-client-connection#uo-connectedtime)

[Cliente e connessione](IT-UO-Topic-client-connection)

Restituisce il timbro del calendario dell'ultimo ingresso riuscito del personaggio nel mondo. Ti aiuta a capire se la connessione è cambiata durante l'attesa o la pausa prima di continuare la stessa attività.


<a id="api-uo-date"></a>
### [UO.Date](IT-UO-Topic-scripts-runtime#uo-date)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Legge la data del calendario locale del computer con il numero YYMMDD. Utile per nominare una serie di attività giornaliere o rilevare cambiamenti di data.


<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](IT-UO-Topic-client-connection#uo-disconnectedtime)

[Cliente e connessione](IT-UO-Topic-client-connection)

Restituisce il timbro del calendario dell'ultima volta che la connessione al gioco è stata persa. È necessario per diagnosticare un'interruzione e stimare la durata di una connessione completata e non per determinare il numero di tentativi di accesso.


<a id="api-uo-exec"></a>
### [UO.Exec](IT-UO-Topic-scripts-runtime#uo-exec)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Esegue un comando di gioco di testo o esegue un delegato C# registrato o un file C# caricato.


<a id="api-uo-getping"></a>
### [UO.GetPing](IT-UO-Topic-client-connection#uo-getping)

[Cliente e connessione](IT-UO-Topic-client-connection)

Legge il ritardo di risposta del server di gioco. Senza discussione, utilizza l'ultima dimensione; con un timeout richiede una nuova risposta.


<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](IT-UO-Topic-movement#uo-getrunmounttimer)

[Movimento](IT-UO-Topic-movement)

Mostra l'intervallo configurato di un passo di corsa del cavallo in millisecondi. Utile per verificare la modalità, stimare i tempi e salvare l'impostazione prima di rallentare temporaneamente.


<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](IT-UO-Topic-movement#uo-getrununmounttimer)

[Movimento](IT-UO-Topic-movement)

Mostra l'intervallo configurato di un passo di camminata in millisecondi. Utile per verificare la modalità, stimare i tempi e salvare l'impostazione prima di rallentare temporaneamente.


<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](IT-UO-Topic-scripts-runtime#uo-getscriptname)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Legge il nome visualizzato della corsa attiva.


<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](IT-UO-Topic-scripts-runtime#uo-getscriptscount)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Conta le esecuzioni attive in questo client.


<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](IT-UO-Topic-scripts-runtime#uo-getscriptslist)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Restituisce gli indici degli script numerici correnti.


<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](IT-UO-Topic-scripts-runtime#uo-getscriptstate)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Legge lo stato di esecuzione per indice.


<a id="api-uo-hide"></a>
### [UO.Hide](IT-UO-Topic-client-ui#uo-hide)

[Client UI](IT-UO-Topic-client-ui)

Senza argomento, consente a un mirino di nascondere localmente un oggetto o un personaggio. Hide(serial) nasconde l'oggetto caricato specificato sul lato client. Non puoi nasconderti. L'oggetto server non viene eliminato, la capacità Nascondiglio non viene applicata; gli aggiornamenti del server potrebbero rendere nuovamente visibile l'oggetto.

<a id="api-uo-linetime"></a>
### [UO.LineTime](IT-UO-Topic-journal#uo-linetime)

[Journal](IT-UO-Topic-journal)

Restituisce il timestamp del calendario della voce di registro selezionata.


<a id="api-uo-openide"></a>
### [UO.OpenIDE](IT-UO-Topic-client-ui#uo-openide)

[Client UI](IT-UO-Topic-client-ui)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](IT-UO-Topic-scripts-runtime#uo-pauseresumescript)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Attiva/disattiva la pausa manuale di una corsa attiva. Utilizzare per interrompere temporaneamente l'estrazione o un'altra procedura senza perdere i progressi attuali.


<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](IT-UO-Topic-movement-Part-2#uo-setrunmounttimer)

[Movimento](IT-UO-Topic-movement)

Imposta l'intervallo di passi per correre a cavallo. Utilizzare per rallentare intenzionalmente o tornare alla velocità standard. Con questo comando non puoi accelerare il movimento oltre il tempo standard.


<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](IT-UO-Topic-movement-Part-2#uo-setrununmounttimer)

[Movimento](IT-UO-Topic-movement)

Imposta l'intervallo del passo di camminata. Utilizzare per rallentare intenzionalmente o tornare alla velocità standard. Con questo comando non puoi accelerare il movimento oltre il tempo standard.


<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](IT-UO-Topic-scripts-runtime#uo-setscriptname)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Modifica il nome visualizzato di una corsa attiva. Aiuta a distinguere tra le attività in esecuzione nell'elenco e tramite GetScriptName.


<a id="api-uo-startscript"></a>
### [UO.StartScript](IT-UO-Topic-scripts-runtime#uo-startscript)

[Script e runtime](IT-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](IT-UO-Topic-scripts-runtime#uo-stopallscripts)

[Script e runtime](IT-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopscript"></a>
### [UO.StopScript](IT-UO-Topic-scripts-runtime#uo-stopscript)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Richiede l'annullamento di un lancio attivo, incluso uno in pausa. Utilizzare quando è necessario completare questa esecuzione anziché continuare in seguito.


<a id="api-uo-subexists"></a>
### [UO.SubExists](IT-UO-Topic-scripts-runtime#uo-subexists)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Controlla se il delegato C# con il nome specificato è registrato con l'esecuzione corrente. Si tratta di un registro delle funzioni di callback per una determinata sessione, senza ricercare automaticamente metodi arbitrari attraverso la riflessione; gli input di file caricati esplicitamente sono accessibili anche tramite chiave.


<a id="api-uo-terminate"></a>
### [UO.Terminate](IT-UO-Topic-scripts-runtime#uo-terminate)

[Script e runtime](IT-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-time"></a>
### [UO.Time](IT-UO-Topic-scripts-runtime#uo-time)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Legge l'ora locale del giorno del computer utilizzando il numero HHMMSS. Comodo per selezionare il tempo di funzionamento consentito, non per misurare la durata.


<a id="api-uo-timer"></a>
### [UO.Timer](IT-UO-Topic-scripts-runtime#uo-timer)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Legge il tempo di esecuzione del runtime corrente in decimi di secondo. Adatto per i tuoi ritardi e segni di azione.


<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](IT-UO-Topic-client-ui#uo-updatefigure)

[Client UI](IT-UO-Topic-client-ui)

Sostituisce la descrizione di una figura esistente sulla mappa locale.


<a id="api-uo-UO.Wait"></a>
### UO.Wait

[Script e runtime](IT-UO-Topic-scripts-runtime)

Sospende l'esecuzione dello script per il tempo specificato.

<a id="api-uo-waiting"></a>
### [UO.Waiting](IT-UO-Topic-scripts-runtime#uo-waiting)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Controlla se le risposte preparate rimangono nella coda di destinazione.
