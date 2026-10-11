[Українська](Runtime-API-09-Client-Control) · [Русский](RU-Runtime-API-09-Client-Control) · [English](EN-Runtime-API-09-Client-Control) · [Deutsch](DE-Runtime-API-09-Client-Control) · [Français](FR-Runtime-API-09-Client-Control) · [Italiano](IT-Runtime-API-09-Client-Control) · [Español](ES-Runtime-API-09-Client-Control) · [繁體中文](ZH-TW-Runtime-API-09-Client-Control) · [日本語](JA-Runtime-API-09-Client-Control) · [한국어](KO-Runtime-API-09-Client-Control)

# Runtime API - Gestione clienti

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-click"></a>
### [UO.Click](IT-UO-Topic-mouse-keyboard#uo-click)

[Mouse e tastiera](IT-UO-Topic-mouse-keyboard)

Fa un singolo clic (da non confondere con l'uso di un mirino) su un oggetto, che di solito fa apparire il nome dell'oggetto.

<a id="api-uo-clickonobject"></a>
### [UO.ClickOnObject](IT-UO-Topic-items#uo-clickonobject)

[Oggetti](IT-UO-Topic-items)

Invia un singolo clic su un oggetto con l'ObjID specificato.

<a id="api-uo-clienthide"></a>
### [UO.ClientHide](IT-UO-Topic-client-ui#uo-clienthide)

[Client UI](IT-UO-Topic-client-ui)

Fa sì che il serial specificato venga nascosto localmente tramite il bridge client. Restituisce 1 dopo la chiamata, quindi questo risultato non prova che l'oggetto esistesse o fosse nascosto. Per la selezione interattiva, utilizzare Hide().

<a id="api-uo-hide"></a>
### [UO.Hide](IT-UO-Topic-client-ui#uo-hide)

[Client UI](IT-UO-Topic-client-ui)

Senza argomento, consente a un mirino di nascondere localmente un oggetto o un personaggio. Hide(serial) nasconde l'oggetto caricato specificato sul lato client. Non puoi nasconderti. L'oggetto server non viene eliminato, la capacità Nascondiglio non viene applicata; gli aggiornamenti del server potrebbero rendere nuovamente visibile l'oggetto.

<a id="api-uo-lclick"></a>
### [UO.LClick](IT-UO-Topic-mouse-keyboard#uo-lclick)

[Mouse e tastiera](IT-UO-Topic-mouse-keyboard)

Sposta il puntatore su x,y ed emula un clic singolo/doppio sinistro/destro in base al nome del comando. Le coordinate si riferiscono alla finestra del client, non alle celle del mondo di gioco.

<a id="api-uo-ldblclick"></a>
### [UO.LDblClick](IT-UO-Topic-mouse-keyboard#uo-ldblclick)

[Mouse e tastiera](IT-UO-Topic-mouse-keyboard)

Sposta il puntatore su x,y ed emula un clic singolo/doppio sinistro/destro in base al nome del comando. Le coordinate si riferiscono alla finestra del client, non alle celle del mondo di gioco.

<a id="api-uo-rclick"></a>
### [UO.RClick](IT-UO-Topic-mouse-keyboard#uo-rclick)

[Mouse e tastiera](IT-UO-Topic-mouse-keyboard)

Sposta il puntatore su x,y ed emula un clic singolo/doppio sinistro/destro in base al nome del comando. Le coordinate si riferiscono alla finestra del client, non alle celle del mondo di gioco.

<a id="api-uo-rdblclick"></a>
### [UO.RDblClick](IT-UO-Topic-mouse-keyboard#uo-rdblclick)

[Mouse e tastiera](IT-UO-Topic-mouse-keyboard)

Sposta il puntatore su x,y ed emula un clic singolo/doppio sinistro/destro in base al nome del comando. Le coordinate si riferiscono alla finestra del client, non alle celle del mondo di gioco.
