[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# Runtime API - Elementi

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-addtype"></a>
### [UO.AddType](IT-UO-Topic-items#uo-addtype)

[Oggetti](IT-UO-Topic-items)

Memorizza un nome descrittivo per l'elemento o il tipo di grafica del corpo mobile. Ad esempio, dopo UO.AddType("bandage", 0x0E21) è possibile cercare o utilizzare bende attraverso il nome "benda" senza ripetere il numerico type su ogni riga. Questo significa impostare un nome → Mappatura grafica, non creare un elemento o ricordare uno specifico ID.


<a id="api-uo-count"></a>
### [UO.Count](IT-UO-Topic-search#uo-count)

[Cerca](IT-UO-Topic-search)

Esegue una ricerca e riassume le unità degli elementi trovati.


<a id="api-uo-countex"></a>
### [UO.CountEx](IT-UO-Topic-search#uo-countex)

[Cerca](IT-UO-Topic-search)

Esegue una ricerca e riassume le unità degli elementi trovati.


<a id="api-uo-countground"></a>
### [UO.CountGround](IT-UO-Topic-search#uo-countground)

[Cerca](IT-UO-Topic-search)

Esegue una ricerca e riassume le unità degli elementi trovati.


<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](IT-UO-Topic-items#uo-deleteobject)

[Oggetti](IT-UO-Topic-items)

Rimuove il nome dell'oggetto memorizzato dalla tabella di runtime.


<a id="api-uo-dragitem"></a>
### [UO.DragItem](IT-UO-Topic-items#uo-dragitem)

[Oggetti](IT-UO-Topic-items)

Raccoglie un oggetto specifico e lo ricorda per DropItem questo runtime.


<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](IT-UO-Topic-conversion-compatibility#uo-euo2type)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Decodifica la notazione letterale EasyUO in radice 26 con A=0.


<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](IT-UO-Topic-search-Part-2#uo-getfounditems)

[Cerca](IT-UO-Topic-search)

Crea una copia della lista ID dell'ultima ricerca normale.


<a id="api-uo-getserial"></a>
### [UO.GetSerial](IT-UO-Topic-items#uo-getserial)

[Oggetti](IT-UO-Topic-items)

Risolve il nome dell'oggetto nel suo serial e formatta serial come una stringa esadecimale.


<a id="api-uo-gettype"></a>
### [UO.GetType](IT-UO-Topic-items#uo-gettype)

[Oggetti](IT-UO-Topic-items)

Legge il numerico graphic di un elemento o body di un carattere.


<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](IT-UO-Topic-files-json-data#uo-getwordcount)

[File / JSON / Dati](IT-UO-Topic-files-json-data)

Conta i campi di testo non vuoti. Consente di verificare il numero di coordinate prima dell'analisi e di determinare i limiti di enumerazione dell'elenco.


<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](IT-UO-Topic-items#uo-isobjectexists)

[Oggetti](IT-UO-Topic-items)

Verifica la presenza di un oggetto non eliminato nel mondo locale del client.


<a id="api-uo-lastobject"></a>
### [UO.LastObject](IT-UO-Topic-items#uo-lastobject)

[Oggetti](IT-UO-Topic-items)

Legge serial dell'ultimo oggetto utilizzato.


<a id="api-uo-linecount"></a>
### [UO.LineCount](IT-UO-Topic-journal#uo-linecount)

[Journal](IT-UO-Topic-journal)

Legge il numero di righe corrispondenti dall'ultima ricerca.


<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](IT-UO-Topic-journal#uo-linemsgtype)

[Journal](IT-UO-Topic-journal)

Restituisce il tipo di messaggio di rete della voce di registro selezionata.


<a id="api-uo-linetype"></a>
### [UO.LineType](IT-UO-Topic-journal#uo-linetype)

[Journal](IT-UO-Topic-journal)

Restituisce la categoria di testo della voce di registro selezionata.


<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](IT-UO-Topic-items#uo-makefakeitem)

[Oggetti](IT-UO-Topic-items)

Crea o modifica solo un elemento client locale.


<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](IT-UO-Topic-items-Part-2#uo-receiveobjectname)

[Oggetti](IT-UO-Topic-items)

Richiede il nome di un oggetto con una richiesta con un solo clic.


<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](IT-UO-Topic-search-Part-2#uo-setbadobject)

[Cerca](IT-UO-Topic-search)

Esclude dai seguenti percorsi e interroga i percorsi delle celle attorno agli oggetti del mondo caricati selezionati da graphic e hue.
