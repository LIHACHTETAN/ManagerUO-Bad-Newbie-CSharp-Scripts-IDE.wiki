[Українська](Runtime-API-04-Gumps-and-Menus) · [Русский](RU-Runtime-API-04-Gumps-and-Menus) · [English](EN-Runtime-API-04-Gumps-and-Menus) · [Deutsch](DE-Runtime-API-04-Gumps-and-Menus) · [Français](FR-Runtime-API-04-Gumps-and-Menus) · [Italiano](IT-Runtime-API-04-Gumps-and-Menus) · [Español](ES-Runtime-API-04-Gumps-and-Menus) · [繁體中文](ZH-TW-Runtime-API-04-Gumps-and-Menus) · [日本語](JA-Runtime-API-04-Gumps-and-Menus) · [한국어](KO-Runtime-API-04-Gumps-and-Menus)

# Runtime API - Gump e menu

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-automenu"></a>
### [UO.AutoMenu](IT-UO-Topic-menus-context-menus#uoautomenu)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Registra un hook di menu persistente: quando viene visualizzato un menu del server con una didascalia adatta, il client seleziona la voce appropriata. La chiamata non apre il menu e non lo attende in modo sincrono.


<a id="api-uo-cancelallmenuhooks"></a>
### [UO.CancelAllMenuHooks](IT-UO-Topic-menus-context-menus#uocancelallmenuhooks)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Rimuove tutti gli hook automatici registrati dai vecchi menu del server client.


<a id="api-uo-cancelgump"></a>
### [UO.CancelGump](IT-UO-Topic-gumps#uocancelgump)

[Finestre Gump](IT-UO-Topic-gumps)

Chiude il gump del server selezionato tramite un risolutore compatibile CloseSimpleGump.


<a id="api-uo-cancelmenu"></a>
### [UO.CancelMenu](IT-UO-Topic-menus-context-menus#uocancelmenu)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Rimuove tutti gli hook automatici registrati dai vecchi menu del server client.


<a id="api-uo-closeclientgump"></a>
### [UO.CloseClientGump](IT-UO-Topic-gumps#uocloseclientgump)

[Finestre Gump](IT-UO-Topic-gumps)

Rimuove i gump del server locale il cui ServerSerial corrisponde al ID passato.


<a id="api-uo-closemenu"></a>
### [UO.CloseMenu](IT-UO-Topic-menus-context-menus#uoclosemenu)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Cancella tutti i menu del vecchio server attivi tramite CancelForYoko.


<a id="api-uo-closesimplegump"></a>
### [UO.CloseSimpleGump](IT-UO-Topic-client-ui#uoclosesimplegump)

[Client UI](IT-UO-Topic-client-ui)

Chiude localmente un server gump che può essere chiuso da un indice rigoroso.


<a id="api-uo-getgump"></a>
### [UO.GetGump](IT-UO-Topic-gumps#uogetgump)

[Finestre Gump](IT-UO-Topic-gumps)

Legge un campo del gump del server selezionato. Consente di impostare esplicitamente il selettore della finestra.


<a id="api-uo-getgumpbuttonsdescription"></a>
### [UO.GetGumpButtonsDescription](IT-UO-Topic-gumps#uogetgumpbuttonsdescription)

[Finestre Gump](IT-UO-Topic-gumps)

Restituisce le descrizioni dei normali pulsanti gump del server.


<a id="api-uo-getgumpcount"></a>
### [UO.GetGumpCount](IT-UO-Topic-gumps#uogetgumpcount)

[Finestre Gump](IT-UO-Topic-gumps)

Versione breve GetGumpsCount: numero di gump del server attivi.


<a id="api-uo-getgumpfulllines"></a>
### [UO.GetGumpFullLines](IT-UO-Topic-gumps#uogetgumpfulllines)

[Finestre Gump](IT-UO-Topic-gumps)

Restituisce le descrizioni di tutti gli elementi viventi, inclusi i gump dei server nidificati.


<a id="api-uo-getgumpid"></a>
### [UO.GetGumpID](IT-UO-Topic-gumps#uogetgumpid)

[Finestre Gump](IT-UO-Topic-gumps)

Legge l'ID del tipo di finestra GumpID dall'indice Gump del server.


<a id="api-uo-getgumpinfo"></a>
### [UO.GetGumpInfo](IT-UO-Topic-gumps#uogetgumpinfo-1)

[Finestre Gump](IT-UO-Topic-gumps)

Restituisce un'istantanea coerente degli identificatori e degli elementi di un singolo server gump.


<a id="api-uo-getgumpscount"></a>
### [UO.GetGumpsCount](IT-UO-Topic-gumps#uogetgumpscount)

[Finestre Gump](IT-UO-Topic-gumps)

Restituisce il numero di gump del server attivi.


<a id="api-uo-getgumpserial"></a>
### [UO.GetGumpSerial](IT-UO-Topic-gumps#uogetgumpserial)

[Finestre Gump](IT-UO-Topic-gumps)

Legge il proprietario dell'istanza/finestra serial in base all'indice Gump del server.


<a id="api-uo-getgumpshortlines"></a>
### [UO.GetGumpShortLines](IT-UO-Topic-gumps#uogetgumpshortlines)

[Finestre Gump](IT-UO-Topic-gumps)

Restituisce le descrizioni degli elementi di testo e dei pulsanti del server gump.


<a id="api-uo-getlastmenuitems"></a>
### [UO.GetLastMenuItems](IT-UO-Topic-menus-context-menus#uogetlastmenuitems)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Legge le voci del menu del vecchio server già aperto.


<a id="api-uo-getmenuitems"></a>
### [UO.GetMenuItems](IT-UO-Topic-menus-context-menus#uogetmenuitems)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Legge le voci del menu del vecchio server già aperto.


<a id="api-uo-getmenuitemsex"></a>
### [UO.GetMenuItemsEx](IT-UO-Topic-menus-context-menus#uogetmenuitemsex)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Legge le voci del menu del vecchio server già aperto.


<a id="api-uo-gumpautocheckbox"></a>
### [UO.GumpAutoCheckBox](IT-UO-Topic-gumps#uogumpautocheckbox)

[Finestre Gump](IT-UO-Topic-gumps)

Imposta il valore dell'elemento una volta nel primo gump del server adatto; se l'elemento non esiste ancora, salva l'attesa.


<a id="api-uo-gumpautoradiobutton"></a>
### [UO.GumpAutoRadiobutton](IT-UO-Topic-gumps#uogumpautoradiobutton)

[Finestre Gump](IT-UO-Topic-gumps)

Imposta il valore dell'elemento una volta nel primo gump del server adatto; se l'elemento non esiste ancora, salva l'attesa.


<a id="api-uo-gumpexists"></a>
### [UO.GumpExists](IT-UO-Topic-gumps#uogumpexists)

[Finestre Gump](IT-UO-Topic-gumps)

Verifica la presenza di un server Gump utilizzando un selettore o la coppia esatta serial/GumpID.


<a id="api-uo-gumpobject"></a>
### [UO.GumpObject](IT-UO-Topic-gumps#uogumpobject)

[Finestre Gump](IT-UO-Topic-gumps)

Seleziona un server gump esistente per le chiamate successive.


<a id="api-uo-infogump"></a>
### [UO.InfoGump](IT-UO-Topic-diagnostics-introspection#uoinfogump-1)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Apre un ispettore dettagliato della finestra del server: GumpID, Seriale, posizione, dimensioni, pagine, pulsanti e ButtonID, testo, campi di input e pulsanti di opzione. Without an argument, the previously selected or last active server gump is selected. The argument is resolved by GumpID/serial, then by list index. Solo -1 significa finestra selezionata/ultima; other negative int retain the 32-bit ID, such as 0x87654321. The inspected window becomes selected for SendGumpSelect(buttonId). If there is no suitable window, the client reports this; il comando non restituisce nulla.

<a id="api-uo-infogumps"></a>
### [UO.InfoGumps](IT-UO-Topic-diagnostics-introspection#uoinfogumps)

[Diagnostica e introspezione](IT-UO-Topic-diagnostics-introspection)

Senza argomenti, apre un elenco di finestre del server attive, i loro indici, GumpID, serial e dimensioni. Le finestre interne del cliente non sono incluse in questo elenco. Il modulo InfoGumps(gump) apre l'ispettore dettagliato della finestra specificata, come InfoGump(gump). L'elenco riflette lo stato al momento dell'apertura.

<a id="api-uo-isgump"></a>
### [UO.IsGump](IT-UO-Topic-gumps#uoisgump)

[Finestre Gump](IT-UO-Topic-gumps)

Controlla se c'è almeno un server gump attivo.


<a id="api-uo-isgumpcanbeclosed"></a>
### [UO.IsGumpCanBeClosed](IT-UO-Topic-gumps#uoisgumpcanbeclosed)

[Finestre Gump](IT-UO-Topic-gumps)

Controlla se è consentita la chiusura locale del gump del server con il tasto destro del mouse.


<a id="api-uo-lastgump"></a>
### [UO.LastGump](IT-UO-Topic-gumps#uolastgump)

[Finestre Gump](IT-UO-Topic-gumps)

Legge un campo del gump del server selezionato. Utilizza la finestra selezionata da questo script o l'ultimo elemento dell'elenco corrente.


<a id="api-uo-menuhookpresent"></a>
### [UO.MenuHookPresent](IT-UO-Topic-menus-context-menus#uomenuhookpresent)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Legge la presenza di ganci di menu registrati.


<a id="api-uo-menupresent"></a>
### [UO.MenuPresent](IT-UO-Topic-menus-context-menus#uomenupresent)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

MenuPresent chiama direttamente WaitingMenu.


<a id="api-uo-numgumpbutton"></a>
### [UO.NumGumpButton](IT-UO-Topic-gumps#uonumgumpbutton)

[Finestre Gump](IT-UO-Topic-gumps)

Attiva un pulsante gump del server esistente in base all'indice rigoroso della finestra e all'esatto ButtonID.


<a id="api-uo-numgumpcheckbox"></a>
### [UO.NumGumpCheckBox](IT-UO-Topic-gumps#uonumgumpcheckbox)

[Finestre Gump](IT-UO-Topic-gumps)

Imposta lo stato del flag nel server gump per indice.


<a id="api-uo-numgumpradiobutton"></a>
### [UO.NumGumpRadiobutton](IT-UO-Topic-gumps#uonumgumpradiobutton)

[Finestre Gump](IT-UO-Topic-gumps)

Imposta lo stato di un pulsante di opzione in un server gump per indice.


<a id="api-uo-reqvirtuesgump"></a>
### [UO.ReqVirtuesGump](IT-UO-Topic-quests-virtues#uoreqvirtuesgump)

[Missioni e virtù](IT-UO-Topic-quests-virtues)

Richiede la finestra delle virtù di un personaggio.


<a id="api-uo-selectgump"></a>
### [UO.SelectGump](IT-UO-Topic-gumps#uoselectgump)

[Finestre Gump](IT-UO-Topic-gumps)

Seleziona un server gump esistente per le chiamate successive.


<a id="api-uo-sendgumpselect"></a>
### [UO.SendGumpSelect](IT-UO-Topic-gumps#uosendgumpselect)

[Finestre Gump](IT-UO-Topic-gumps)

Invia il ButtonID per il server gump selezionato.


<a id="api-uo-setgump"></a>
### [UO.SetGump](IT-UO-Topic-gumps#uosetgump)

[Finestre Gump](IT-UO-Topic-gumps)

Modifica il campo di un server gump esistente.


<a id="api-uo-waitgump"></a>
### [UO.WaitGump](IT-UO-Topic-gumps#uowaitgump-1)

[Finestre Gump](IT-UO-Topic-gumps)

Registra una sequenza di risposte singole ai pulsanti. L'esecuzione dello script continua immediatamente; l'assenza di una finestra non causa un ritardo di 30 secondi.


<a id="api-uo-waitgumpcheck"></a>
### [UO.WaitGumpCheck](IT-UO-Topic-gumps#uowaitgumpcheck)

[Finestre Gump](IT-UO-Topic-gumps)

Modifica fino a tre campi della casella di controllo del gump corrente.


<a id="api-uo-waitgumpentry"></a>
### [UO.WaitGumpEntry](IT-UO-Topic-gumps#uowaitgumpentry)

[Finestre Gump](IT-UO-Topic-gumps)

Modifica fino a tre campi di testo del gump corrente.


<a id="api-uo-waitingformenu"></a>
### [UO.WaitingForMenu](IT-UO-Topic-menus-context-menus#uowaitingformenu)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Il numero richiesto di apparizioni del menu del server è limitato.


<a id="api-uo-waitingmenu"></a>
### [UO.WaitingMenu](IT-UO-Topic-menus-context-menus#uowaitingmenu)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Legge _world.ServerMenus.Snapshot().Length != 0.


<a id="api-uo-waitmenu"></a>
### [UO.WaitMenu](IT-UO-Topic-menus-context-menus#uowaitmenu-1)

[Menu e menu contestuali](IT-UO-Topic-menus-context-menus)

Registra fino a tre hook di menu utilizzabili una sola volta.
