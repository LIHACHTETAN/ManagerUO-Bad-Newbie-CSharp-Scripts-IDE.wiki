[Українська](Runtime-API-20-Equipment-Operations) · [Русский](RU-Runtime-API-20-Equipment-Operations) · [English](EN-Runtime-API-20-Equipment-Operations) · [Deutsch](DE-Runtime-API-20-Equipment-Operations) · [Français](FR-Runtime-API-20-Equipment-Operations) · [Italiano](IT-Runtime-API-20-Equipment-Operations) · [Español](ES-Runtime-API-20-Equipment-Operations) · [繁體中文](ZH-TW-Runtime-API-20-Equipment-Operations) · [日本語](JA-Runtime-API-20-Equipment-Operations) · [한국어](KO-Runtime-API-20-Equipment-Operations)

# Runtime API - Operazioni sull'attrezzatura

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ogni squadra apre una carta con firme C#, parametri e diversi esempi indipendenti.

<a id="api-uo-dress"></a>
### [UO.Dress](IT-UO-Topic-character#uo-dress)

[Carattere](IT-UO-Topic-character)

Ripristina un set di vestiti con nome salvato in precedenza.


<a id="api-uo-dresssavedset"></a>
### [UO.DressSavedSet](IT-UO-Topic-character#uo-dresssavedset)

[Carattere](IT-UO-Topic-character)

Ripristina un set di vestiti salvato chiamando UO.SetDress() senza nome.


<a id="api-uo-dressspeed"></a>
### [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed)

[Carattere](IT-UO-Topic-character)

Legge o imposta la pausa tra le operazioni di vestizione/svestizione nel runtime corrente. Aiuta a evitare di inviare una serie di azioni troppo rapidamente per le regole del server.


<a id="api-uo-equip"></a>
### [UO.Equip](IT-UO-Topic-character#uo-equip)

[Carattere](IT-UO-Topic-character)

Equipaggia l'oggetto selezionato al livello specificato del tuo personaggio.


<a id="api-uo-equipdressset"></a>
### [UO.EquipDressSet](IT-UO-Topic-character#uo-equipdressset)

[Carattere](IT-UO-Topic-character)

Nome alternativo DressSavedSet: ripristina lo stesso set di vestiti senza nome.


<a id="api-uo-equipitems"></a>
### [UO.EquipItems](IT-UO-Topic-character#uo-equipitems)

[Carattere](IT-UO-Topic-character)

Equipaggia un oggetto o una serie di oggetti. Lo strato di ogni articolo è determinato dai suoi dati indossabili, quindi l'articolo può essere indossato da uno zaino.


<a id="api-uo-equiplastweapon"></a>
### [UO.EquipLastWeapon](IT-UO-Topic-character#uo-equiplastweapon)

[Carattere](IT-UO-Topic-character)

Richiede il riequipaggiamento degli ultimi oggetti salvati per la mano destra e sinistra.


<a id="api-uo-equipt"></a>
### [UO.EquipT](IT-UO-Topic-character#uo-equipt)

[Carattere](IT-UO-Topic-character)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getequipment"></a>
### [UO.GetEquipment](IT-UO-Topic-character-Part-2#uo-getequipment)

[Carattere](IT-UO-Topic-character)

Legge l'elenco delle apparecchiature su livelli di oggetti diversi da zero.


<a id="api-uo-getlayer"></a>
### [UO.GetLayer](IT-UO-Topic-items#uo-getlayer)

[Oggetti](IT-UO-Topic-items)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-getlayercount"></a>
### [UO.GetLayerCount](IT-UO-Topic-world-geometry#uo-getlayercount)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Conta i record di geometria non terrestre in una cella.


<a id="api-uo-getplayerstatustext"></a>
### [UO.GetPlayerStatusText](IT-UO-Topic-character-Part-2#uo-getplayerstatustext)

[Carattere](IT-UO-Topic-character)

Genera un breve testo con il nome e la salute dell'oggetto.


<a id="api-uo-gettilelayer"></a>
### [UO.GetTileLayer](IT-UO-Topic-world-geometry#uo-gettilelayer)

[Mondo e geometria](IT-UO-Topic-world-geometry)

Legge il numero del livello dell'apparecchiatura dalla voce Tiledata.


<a id="api-uo-objatlayer"></a>
### [UO.ObjAtLayer](IT-UO-Topic-character-Part-4#uo-objatlayer)

[Carattere](IT-UO-Topic-character)

Trova un oggetto nel livello specificato dell'equipaggiamento del tuo personaggio.


<a id="api-uo-objatlayerex"></a>
### [UO.ObjAtLayerEx](IT-UO-Topic-character-Part-4#uo-objatlayerex)

Legge un elemento/contenitore nel livello specificato per il carattere caricato specificato.

Restituisce il numero di serie (ID) dell'articolo equipaggiato nel livello specificato del cellulare specificato.

<a id="api-uo-setdress"></a>
### [UO.SetDress](IT-UO-Topic-character-Part-4#uo-setdress)

[Carattere](IT-UO-Topic-character)

Ricorda gli indumenti e le armature attualmente indossati per il successivo restauro.


<a id="api-uo-setdressspeed"></a>
### [UO.SetDressSpeed](IT-UO-Topic-character-Part-4#uo-setdressspeed)

[Carattere](IT-UO-Topic-character)

Imposta una pausa tra le richieste di cambio d'abito.


<a id="api-uo-undress"></a>
### [UO.Undress](IT-UO-Topic-character-Part-5#uo-undress)

[Carattere](IT-UO-Topic-character)

Rimuove vestiti e armature dagli strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Mani, capelli, barba, zaino, cavalcatura e sponda non sono interessati.


<a id="api-uo-unequip"></a>
### [UO.Unequip](IT-UO-Topic-character-Part-5#uo-unequip)

[Carattere](IT-UO-Topic-character)

Rimuove il suo oggetto dallo strato specificato nel suo zaino.


<a id="api-uo-unequipitems"></a>
### [UO.UnequipItems](IT-UO-Topic-character-Part-5#uo-unequipitems)

[Carattere](IT-UO-Topic-character)

Ripone nello zaino gli oggetti personali elencati. ID dell'oggetto di qualcun altro non rimuove il tuo oggetto dallo stesso livello.


<a id="api-uo-unsetdress"></a>
### [UO.UnsetDress](IT-UO-Topic-character-Part-5#uo-unsetdress)

[Carattere](IT-UO-Topic-character)

Elimina una voce per un set di vestiti con nome senza rimuovere gli articoli.


<a id="api-uo-wearitem"></a>
### [UO.WearItem](IT-UO-Topic-character-Part-5#uo-wearitem)

[Carattere](IT-UO-Topic-character)

Equipaggia l'oggetto selezionato sul livello numerico del tuo personaggio.
