[Українська](Runtime-API-37-Search-Filters) · [Русский](RU-Runtime-API-37-Search-Filters) · [English](EN-Runtime-API-37-Search-Filters) · [Deutsch](DE-Runtime-API-37-Search-Filters) · [Français](FR-Runtime-API-37-Search-Filters) · [Italiano](IT-Runtime-API-37-Search-Filters) · [Español](ES-Runtime-API-37-Search-Filters) · [繁體中文](ZH-TW-Runtime-API-37-Search-Filters) · [日本語](JA-Runtime-API-37-Search-Filters) · [한국어](KO-Runtime-API-37-Search-Filters)

# Runtime API — Filtri di ricerca

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-addchatuserignore"></a>
### [UO.AddChatUserIgnore](IT-UO-Topic-speech-chat#uo-addchatuserignore)

[Parlato e chat](IT-UO-Topic-speech-chat)

Aggiunge il nome del mittente all'elenco di filtraggio dei messaggi di registro locale. Il filtro opera su questo client e non invia una richiesta al server.


<a id="api-uo-addgumpignorebyid"></a>
### [UO.AddGumpIgnoreByID](IT-UO-Topic-gumps#uo-addgumpignorebyid)

[Finestre Gump](IT-UO-Topic-gumps)

Aggiunge il gump numerico ID all'elenco delle eccezioni locali utilizzato da `UO.GetGumpInfo`.


<a id="api-uo-addgumpignorebyserial"></a>
### [UO.AddGumpIgnoreBySerial](IT-UO-Topic-gumps#uo-addgumpignorebyserial)

[Finestre Gump](IT-UO-Topic-gumps)

Aggiunge il serial gump all'elenco delle eccezioni locali utilizzato da `UO.GetGumpInfo`.


<a id="api-uo-addignorelist"></a>
### [UO.AddIgnoreList](IT-UO-Topic-search#uo-addignorelist)

[Cerca](IT-UO-Topic-search)

Prepara un insieme di cose con nome che dovrebbero essere saltate durante la ricerca: ad esempio, non selezionare l'oro o non selezionare cose di un certo colore. La regola è specificata da type e hue, quindi si applica a tutti gli oggetti idonei, compresi quelli apparsi successivamente. Dopo l'impostazione, abilitare la composizione tramite SelectIgnoreList.


<a id="api-uo-addjournalignore"></a>
### [UO.AddJournalIgnore](IT-UO-Topic-journal#uo-addjournalignore)

[Journal](IT-UO-Topic-journal)

Aggiunge un filtro di testo locale per le voci del registro di gioco ClassicUO.


<a id="api-uo-clearchatuserignore"></a>
### [UO.ClearChatUserIgnore](IT-UO-Topic-speech-chat#uo-clearchatuserignore)

[Parlato e chat](IT-UO-Topic-speech-chat)

Rimuove tutti i filtri del nome mittente senza distinzione tra maiuscole e minuscole JournalManager.


<a id="api-uo-cleargumpsignore"></a>
### [UO.ClearGumpsIgnore](IT-UO-Topic-gumps#uo-cleargumpsignore)

[Finestre Gump](IT-UO-Topic-gumps)

Cancella entrambi i set di runtime Gump ID e Gump serial ignorati.


<a id="api-uo-clearignorelist"></a>
### [UO.ClearIgnoreList](IT-UO-Topic-search#uo-clearignorelist)

[Cerca](IT-UO-Topic-search)

Reimposta le eccezioni di ricerca. Con un nome - solo un set type/hue. Nessun argomento: tutti gli insiemi con nome e tutti serial aggiunti tramite Ignore. È utile iniziare un nuovo ordinamento con regole pulite.


<a id="api-uo-clearjournalignore"></a>
### [UO.ClearJournalIgnore](IT-UO-Topic-journal#uo-clearjournalignore)

[Journal](IT-UO-Topic-journal)

Rimuove tutti i filtri di testo JournalManager.


<a id="api-uo-deleteignorelist"></a>
### [UO.DeleteIgnoreList](IT-UO-Topic-search#uo-deleteignorelist)

[Cerca](IT-UO-Topic-search)

Rimuove l'intero filtro denominato o le regole selezionate al suo interno. Da utilizzare quando è necessario consentire di nuovo nella ricerca un particolare type o hue, mantenendo le altre eccezioni.


<a id="api-uo-getignorelist"></a>
### [UO.GetIgnoreList](IT-UO-Topic-search-Part-2#uo-getignorelist)

[Cerca](IT-UO-Topic-search)

Mostra lo specifico ID aggiunto al filtro serial tramite Ignore. Aiuta a verificare quali elementi sono già stati elaborati e sono esclusi dalla ricerca. Le regole denominate type/hue da AddIgnoreList non sono incluse in questo array.


<a id="api-uo-ignore"></a>
### [UO.Ignore](IT-UO-Topic-search-Part-2#uo-ignore)

[Cerca](IT-UO-Topic-search)

Aggiunge o rimuove serial dalla normale lista di ricerca ignorata.


<a id="api-uo-ignoreoff"></a>
### [UO.IgnoreOff](IT-UO-Topic-search-Part-2#uo-ignoreoff)

[Cerca](IT-UO-Topic-search)

Rimuove un serial dalla normale lista da ignorare.


<a id="api-uo-ignorereset"></a>
### [UO.IgnoreReset](IT-UO-Topic-search-Part-2#uo-ignorereset)

[Cerca](IT-UO-Topic-search)

Cancella l'elenco normale di serial ignorati.


<a id="api-uo-selectignorelist"></a>
### [UO.SelectIgnoreList](IT-UO-Topic-search-Part-2#uo-selectignorelist)

[Cerca](IT-UO-Topic-search)

Attiva/disattiva il filtro di ricerca denominato attivo. È utile modificare l'insieme di eccezioni tra mining, sorting e targeting senza eliminare le regole salvate. Questo comando non esegue la ricerca stessa.
