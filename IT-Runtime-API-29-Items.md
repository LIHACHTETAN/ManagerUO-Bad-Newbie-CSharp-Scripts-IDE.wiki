[Українська](Runtime-API-29-Items) · [Русский](RU-Runtime-API-29-Items) · [English](EN-Runtime-API-29-Items) · [Deutsch](DE-Runtime-API-29-Items) · [Français](FR-Runtime-API-29-Items) · [Italiano](IT-Runtime-API-29-Items) · [Español](ES-Runtime-API-29-Items) · [繁體中文](ZH-TW-Runtime-API-29-Items) · [日本語](JA-Runtime-API-29-Items) · [한국어](KO-Runtime-API-29-Items)

# Runtime API - Elementi

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-addtype"></a>
### [UO.AddType](IT-UO-Topic-items#uo-addtype)

[Oggetti](IT-UO-Topic-items)

L'elenco dei tipi si trova nella scheda Tipi di oggetto.

<a id="api-uo-count"></a>
### [UO.Count](IT-UO-Topic-search#uo-count)

[Cerca](IT-UO-Topic-search)

Cerca oggetti di tipo ObjType nello zaino del personaggio (solo al livello superiore, senza sottocontenitori) e restituisce il conteggio totale comprese le pile ( FindFullQuantity ).

<a id="api-uo-countex"></a>
### [UO.CountEx](IT-UO-Topic-search#uo-countex)

[Cerca](IT-UO-Topic-search)

Cerca elementi con tipo ObjType e colore Colore nel contenitore specificato (solo livello superiore, nessun sottocontenitore) e restituisce il conteggio totale inclusi gli stack ( FindFullQuantity ).

<a id="api-uo-countground"></a>
### [UO.CountGround](IT-UO-Topic-search#uo-countground)

[Cerca](IT-UO-Topic-search)

Cerca elementi di tipo ObjType a terra e restituisce il conteggio totale comprese le pile ( FindFullQuantity ).

<a id="api-uo-deleteobject"></a>
### [UO.DeleteObject](IT-UO-Topic-items#uo-deleteobject)

[Oggetti](IT-UO-Topic-items)

Rimuove il nome dell'oggetto memorizzato dalla tabella di runtime. Non rimuove l'oggetto dal mondo di gioco. Se non c'è nessun nome, lo segnala.

<a id="api-uo-dragitem"></a>
### [UO.DragItem](IT-UO-Topic-items#uo-dragitem)

[Oggetti](IT-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-euo2type"></a>
### [UO.EUO2Type](IT-UO-Topic-conversion-compatibility#uo-euo2type)

[Conversione e compatibilità](IT-UO-Topic-conversion-compatibility)

Decodifica la lettera EasyUO in un identificatore numerico. Entrambi i comandi utilizzano DecodeEasyUoId; il risultato è int, non una stringa esadecimale.

<a id="api-uo-getfounditems"></a>
### [UO.GetFoundItems](IT-UO-Topic-search-Part-2#uo-getfounditems)

[Cerca](IT-UO-Topic-search)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-getserial"></a>
### [UO.GetSerial](IT-UO-Topic-items#uo-getserial)

[Oggetti](IT-UO-Topic-items)

Restituisce il parametro dell'oggetto (per impostazione predefinita - il personaggio del giocatore) - serie.

<a id="api-uo-gettype"></a>
### [UO.GetType](IT-UO-Topic-items#uo-gettype)

[Oggetti](IT-UO-Topic-items)

Restituisce il tipo artistico (art ID) dell'oggetto con l'ObjID specificato.

<a id="api-uo-getwordcount"></a>
### [UO.GetWordCount](IT-UO-Topic-files-json-data#uo-getwordcount)

[File / JSON / Dati](IT-UO-Topic-files-json-data)

Restituisce il numero di parti non vuote di una stringa. Senza delimitatore, i delimitatori sono caratteri di spazio bianco; una stringa non vuota specificata esplicitamente viene utilizzata come delimitatore esatto.

<a id="api-uo-isobjectexists"></a>
### [UO.IsObjectExists](IT-UO-Topic-items#uo-isobjectexists)

[Oggetti](IT-UO-Topic-items)

Restituisce true se l'oggetto con ID specificato esiste nella cache degli oggetti locale, altrimenti false .

<a id="api-uo-lastobject"></a>
### [UO.LastObject](IT-UO-Topic-items#uo-lastobject)

[Oggetti](IT-UO-Topic-items)

Restituisce il numero di serie (ID) dell'ultimo oggetto utilizzato tramite UseObject, UseType o metodi simili.

<a id="api-uo-linecount"></a>
### [UO.LineCount](IT-UO-Topic-journal#uo-linecount)

[Journal](IT-UO-Topic-journal)

Restituisce il numero di corrispondenze trovate dall'ultima chiamata a InJournal o InJournalBetweenTimes .

<a id="api-uo-linemsgtype"></a>
### [UO.LineMsgType](IT-UO-Topic-journal#uo-linemsgtype)

[Journal](IT-UO-Topic-journal)

Restituisce il tipo di messaggio dell'ultima voce di registro trovata.

<a id="api-uo-linetype"></a>
### [UO.LineType](IT-UO-Topic-journal#uo-linetype)

[Journal](IT-UO-Topic-journal)

Restituisce il codice del tipo dell'ultima voce di registro trovata.

<a id="api-uo-makefakeitem"></a>
### [UO.MakeFakeItem](IT-UO-Topic-items#uo-makefakeitem)

[Oggetti](IT-UO-Topic-items)

Creates or updates a **local client-side ground `Item`** through the ClassicUO `World` item collection. The item is made drawable, receives the requested graphic/hue/count and world coordinates, and uses the current player's Z coordinate. When `serial=0`, C# allocates a free local item serial automatically.

<a id="api-uo-receiveobjectname"></a>
### [UO.ReceiveObjectName](IT-UO-Topic-items-Part-2#uo-receiveobjectname)

[Oggetti](IT-UO-Topic-items)

Invia un singolo clic su un oggetto per richiedere un nome. Se è specificato il timeout, attende che appaia un nome non vuoto fino a questo periodo, controllando almeno 25 ms; timeout in millisecondi. Senza il secondo argomento non c'è lunga attesa. Il comando non restituisce nulla; leggi il nome con GetName.

<a id="api-uo-setbadobject"></a>
### [UO.SetBadObject](IT-UO-Topic-search-Part-2#uo-setbadobject)

[Cerca](IT-UO-Topic-search)

Contrassegna gli oggetti del tipo e del colore specificati come impraticabili entro il raggio specificato per il sistema di ricerca del percorso.
