# UO.DeleteIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rimuove l'intero filtro denominato o le regole selezionate al suo interno. Da utilizzare quando è necessario riammettere nella ricerca uno type o hue specifico, mantenendo le altre esclusioni.

## Sintassi esatta

```text
UO.DeleteIgnoreList(list:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## Parametri

- `list` — Un nome arbitrario non vuoto, ad esempio "loot_skip". Il nome non fa distinzione tra maiuscole e minuscole. Questo non è il nome dell'articolo, non serial del contenitore e non il nome di FindList.
- `type` — Articolo Graphic/type o body mobile. Ad esempio, 0x0EED è oro, 0x0191 è un corpo umano femminile. Numero o stringa numerica ("0x0EED", "3821"); -1/altro negativo/0xFFFF - qualsiasi type. Non sono ammessi valori superiori a 65535. Per più type, aggiungi più regole. Se non trasferito, eliminare l'intero elenco; se trasmesso senza color - tutte le regole di questo particolare type.
- `color` — Hue: 0 - solo non verniciato, 0x0044 - esempio di colore esatto; negativo o 0xFFFF - qualsiasi. Non sono ammessi valori superiori a 65535. In Add il valore predefinito è -1. Type e hue all'interno di una regola sono collegati da una condizione AND; regole diverse - OPPURE. Durante l'eliminazione, imposta l'esatta maschera della regola; -1 rimuove la regola "qualsiasi colore" anziché tutti i singoli colori.

## Restituisce

Unit - nessun valore. Utilizzare come riga separata senza VAR result = e senza selezionare =True. Il comando modifica il filtro locale; non restituisce il numero di elementi e non invia nulla al server.

## Comportamento

- Il numero 3821 e la stringa "0x0EED" denotano uno type. Cancellare una regola inesistente non cambia nulla. Il nome della lista selezionata viene mantenuto anche se la lista stessa viene cancellata; diventa vuoto.
- L'elenco denominato contiene le regole graphic/type + hue e l'elenco regolare Ignore contiene lo specifico serial. Si tratta di filtri diversi: vengono combinati quando la ricerca li supporta. Gli oggetti rimangono visibili e accessibili direttamente UseObject/MoveItem; Questo non è Hide e non è un divieto di azioni.
- Il nome dell'elenco non fa distinzione tra maiuscole e minuscole; gli spazi sul bordo vengono rimossi. È attivo un elenco denominato, inizialmente default. AddIgnoreList non lo seleziona automaticamente. SelectIgnoreList("") disabilita solo il filtro denominato.
- Le regole si applicano alle nuove ricerche, inclusi gli elementi caricati DOPO essere stati aggiunti. L'array già ricevuto e il risultato precedente FindCount non vengono ricalcolati fino ad una nuova ricerca. Non selezionare un elenco con la regola -1,-1 a meno che tu non voglia escludere tutto.
- Il filtro prende in considerazione FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx e le selezioni estese GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=True, dove previsto, bypassa sia serial che type/hue. L'enumerazione completa GetContent/GetEquipment, GetWorldItems() senza argomenti e l'enumerazione verbale FindMobile(human,near,...) non utilizzano queste regole.
- GetIgnoreList restituisce solo serial aggiunto esplicitamente; le righe dell'elenco denominato non sono incluse in questo array. IgnoreReset cancella l'intero filtro serial, IgnoreOff(serial) cancella un'eccezione serial; le regole nominate vengono preservate. ClearIgnoreList() senza argomenti cancella entrambe le visualizzazioni.
- Lo stato appartiene allo stato generale degli script del profilo cliente; la modifica influisce su altri script con questo stato. Le impostazioni sono incluse nell'istantanea salvata. Dopo aver modificato le regole, un altro script può già eseguire una ricerca con l'istantanea scattata in precedenza: la ricerca successiva vedrà l'aggiornamento.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Analizza il nome dell'elenco e gli argomenti numerici; chiama Add/Remove/Clear o modifica SelectedIgnoreList.

Unit: nessun valore. Non interroga il server e non sposta gli elementi.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. FilterFor

La ricerca ottiene un'istantanea immutabile dell'elenco selezionato una volta.

Il set serial non cresce quando vengono caricati nuovi elementi. Un nome vuoto disabilita il filtro denominato.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `FilterFor`.

#### 3. Matches

Controlla l'esatto type/hue e le maschere di qualsiasi type/hue.

Le coppie di numeri vengono controllate senza analizzare le stringhe su ciascun oggetto.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `Matches`.

#### 4. FindType

Combina le regole dell'elenco selezionato con il filtro serial e altre condizioni di ricerca.

L'oggetto escluso non viene incluso nel nuovo risultato/contatore.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

#### 5. FindList

Applica un'istantanea del filtro con lo stesso nome alle righe dell'oggetto FindList selezionato.

La modalità includeIgnored ignora sia le regole denominate che le eccezioni serial.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

Gli esempi separano la configurazione dell'elenco dall'inclusione dell'elenco e dalla ricerca. I nomi degli elenchi sono arbitrari; 0x0EED è graphic d'oro, non ID di uno stack separato.


## Esempi

### Elimina l'intero set

```vb
SUB Main()
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.SelectIgnoreList("temporary")
    UO.DeleteIgnoreList("temporary")
    VAR gold = UO.FindType(0x0EED, -1, "ground")
    # Ora il risultato dipende dal mondo e dalle solite eccezioni serial.
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Viene eliminato solo temporary. Vengono mantenuti gli altri elenchi e Ignore(serial).

### Consenti tutte le colorazioni di uno type

```vb
SUB Main()
    # Entrambe le regole della veste sono state rimosse, ma rimane la regola d'oro. Una regola generale -1,type-any di altro tipo, se aggiunta, non viene cancellata.
    UO.AddIgnoreList("sort", 0x1F03, 0)
    UO.AddIgnoreList("sort", 0x1F03, 0x0044)
    UO.AddIgnoreList("sort", 0x0EED)
    UO.DeleteIgnoreList("sort", 0x1F03)
    UO.SelectIgnoreList("sort")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Entrambe le regole della veste sono state rimosse, ma rimane la regola d'oro. Una regola generale -1,type-any di altro tipo, se aggiunta, non viene cancellata.

### Rimuovi solo la regola del colore esatta

```vb
SUB Main()
    # 68 = 0x0044: le forme numeriche sono le stesse. Restano escluse le vesti non tinte. Se esiste una regola anche per questo type con hue=-1, continuerà ad escludere il colore 68.
    UO.AddIgnoreList("robes", 0x1F03, 0)
    UO.AddIgnoreList("robes", 0x1F03, 0x0044)
    UO.DeleteIgnoreList("robes", "0x1F03", 68)
    UO.SelectIgnoreList("robes")
    VAR robe = UO.FindType(0x1F03, 0x0044, "backpack")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 68 = 0x0044: le forme numeriche sono le stesse. Restano escluse le vesti non tinte. Se esiste una regola anche per questo type con hue=-1, continuerà ad escludere il colore 68.

---

[ru](API-UO-DeleteIgnoreList) · [en](API-UO-DeleteIgnoreList-en) · [uk](API-UO-DeleteIgnoreList-uk) · [de](API-UO-DeleteIgnoreList-de) · [fr](API-UO-DeleteIgnoreList-fr) · [it](API-UO-DeleteIgnoreList-it) · [es](API-UO-DeleteIgnoreList-es) · [zh-tw](API-UO-DeleteIgnoreList-zh-tw) · [ja](API-UO-DeleteIgnoreList-ja) · [ko](API-UO-DeleteIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
