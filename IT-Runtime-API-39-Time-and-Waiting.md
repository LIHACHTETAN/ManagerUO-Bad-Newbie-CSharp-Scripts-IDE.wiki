[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# Runtime API - Tempo e attesa

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](IT-API-UO-AddRecall)

[Magia](IT-UO-Topic-magic)

Il comando viene utilizzato per aggiungere un addebito di raccolta al runbook dell'oggetto standard.

<a id="api-uo-callsub"></a>
### [UO.CallSub](IT-API-UO-CallSub)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Passa il nome della procedura allo script manager per l'esecuzione. La procedura deve essere accessibile al cliente; l'esistenza può essere verificata da SubExists. Non accetta il corpo del programma al posto del nome.

<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](IT-API-UO-ConnectedTime)

[Cliente e connessione](IT-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-date"></a>
### [UO.Date](IT-API-UO-Date)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Restituisce un numero nella forma YYMMDD, dove DD è il giorno, MM è il mese, YY è l'anno (i prossimi anni sono solo una cifra su due)

<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](IT-API-UO-DisconnectedTime)

[Cliente e connessione](IT-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-exec"></a>
### [UO.Exec](IT-API-UO-Exec)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Nel file di script caricato, esegue la funzione name.

<a id="api-uo-getping"></a>
### [UO.GetPing](IT-API-UO-GetPing)

[Cliente e connessione](IT-UO-Topic-client-connection)

Senza argomento, restituisce il ServerPing memorizzato dalle statistiche di connessione. Un modulo con un timeout avvia un test ping sulla connessione client e attende una risposta fino al tempo specificato in millisecondi. Da non confondere con la funzione separata ICMP Eseguire il ping di un nodo arbitrario.

<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](IT-API-UO-GetRunMountTimer)

[Movimento](IT-UO-Topic-movement)

Restituisce il ritardo (in millisecondi) tra i passaggi durante la corsa mentre si è a cavallo (a cavallo, ecc.).

<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](IT-API-UO-GetRunUnMountTimer)

[Movimento](IT-UO-Topic-movement)

Restituisce il ritardo (in millisecondi) tra i passi quando si corre a piedi (senza cavalcatura), utilizzato dalle funzioni Move* e Step*.

<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](IT-API-UO-GetScriptName)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](IT-API-UO-GetScriptsCount)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](IT-API-UO-GetScriptsList)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](IT-API-UO-GetScriptState)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-hide"></a>
### [UO.Hide](IT-API-UO-Hide)

[Client UI](IT-UO-Topic-client-ui)

Senza argomento, consente a un mirino di nascondere localmente un oggetto o un personaggio. Hide(serial) nasconde l'oggetto caricato specificato sul lato client. Non puoi nasconderti. L'oggetto server non viene eliminato, la capacità Nascondiglio non viene applicata; gli aggiornamenti del server potrebbero rendere nuovamente visibile l'oggetto.

<a id="api-uo-linetime"></a>
### [UO.LineTime](IT-API-UO-LineTime)

[Journal](IT-UO-Topic-journal)

Restituisce il timestamp della riga di log trovata tramite JournalTimestamp; se non è stata trovata alcuna stringa - 0. Questa non è la durata dell'attesa. Le unità corrispondono ai timestamp del registro di questo runtime.

<a id="api-uo-openide"></a>
### [UO.OpenIDE](IT-API-UO-OpenIDE)

[Client UI](IT-UO-Topic-client-ui)

Apre l'editor C#. Senza argomenti, apre una normale finestra dell'editor; con percorso: il file specificato. Il percorso relativo viene risolto dalla directory Autoload, il percorso assoluto viene utilizzato direttamente.

<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](IT-API-UO-PauseResumeScript)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](IT-API-UO-SetRunMountTimer)

[Movimento](IT-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running while mounted**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](IT-API-UO-SetRunUnmountTimer)

[Movimento](IT-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running on foot**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](IT-API-UO-SetScriptName)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-startscript"></a>
### [UO.StartScript](IT-API-UO-StartScript)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](IT-API-UO-StopAllScripts)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopscript"></a>
### [UO.StopScript](IT-API-UO-StopScript)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-subexists"></a>
### [UO.SubExists](IT-API-UO-SubExists)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Restituisce 1 se il manager C# trova una procedura con il nome indicato, 0 altrimenti. La presenza di una procedura non significa che sia già in corso.

<a id="api-uo-terminate"></a>
### [UO.Terminate](IT-API-UO-Terminate)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Interrompe una procedura trovata dal manager C# per nome. Se non c'è, non fa nulla. Il comando non arresta Windows né chiude l'intero client.

<a id="api-uo-time"></a>
### [UO.Time](IT-API-UO-Time)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Restituisce un numero nel formato HHMMSS, dove SS è il secondo, MM è il minuto, YY è l'ora.

<a id="api-uo-timer"></a>
### [UO.Timer](IT-API-UO-Timer)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Restituisce il tempo trascorso dal runtime in decimi di secondo come int. La differenza 10 corrisponde a circa un secondo. Differisce da Timer() senza UO., che restituisce i secondi come double. Il valore è limitato all'intervallo int per periodi di funzionamento molto lunghi.

<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](IT-API-UO-UpdateFigure)

[Client UI](IT-UO-Topic-client-ui)

Replaces the stored geometry/style/text for an existing figure and the next World Map render uses the updated values.

<a id="api-uo-UO.Wait"></a>
### UO.Wait

[Script e runtime](IT-UO-Topic-scripts-runtime)

Sospende l'esecuzione dello script per il tempo specificato.

<a id="api-uo-waiting"></a>
### [UO.Waiting](IT-API-UO-Waiting)

[Script e runtime](IT-UO-Topic-scripts-runtime)

Determina se è impostata la trappola del mirino di uno dei comandi UO.Wait*, come WaitTargetObject, o come Cast 'Fiamma'
