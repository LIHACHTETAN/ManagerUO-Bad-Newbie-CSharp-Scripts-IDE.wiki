# UO.AddIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Prepara un insieme di cose con nome che dovrebbero essere saltate durante la ricerca: ad esempio, non selezionare l'oro o non selezionare cose di un certo colore. La regola è stabilita da type e hue, quindi si applica a tutti gli oggetti idonei, compresi quelli apparsi successivamente. Dopo la configurazione, abilitare la composizione tramite SelectIgnoreList.

## Sintassi esatta

```text
UO.AddIgnoreList(list:Any, type:Any) -> Unit
UO.AddIgnoreList(list:Any, type:Any, color:Any) -> Unit
```

## Parametri

- `list` — Un nome arbitrario non vuoto, ad esempio "loot_skip". Il nome non fa distinzione tra maiuscole e minuscole. Questo non è il nome dell'articolo, non serial del contenitore e non il nome di FindList.
- `type` — Articolo Graphic/type o body mobile. Ad esempio, 0x0EED è oro, 0x0191 è un corpo umano femminile. Numero o stringa numerica ("0x0EED", "3821"); -1/altro negativo/0xFFFF - qualsiasi type. Non sono ammessi valori superiori a 65535. Per più type, aggiungi più regole.
- `color` — Hue: 0 - solo non verniciato, 0x0044 - esempio di colore esatto; negativo o 0xFFFF - qualsiasi. Non sono ammessi valori superiori a 65535. In Add il valore predefinito è -1. Type e hue all'interno di una regola sono collegati da una condizione AND; regole diverse - OPPURE.

## Restituisce

Unit - nessun valore. Utilizzare come riga separata senza VAR result = e senza selezionare =True. Il comando modifica il filtro locale; non restituisce il numero di elementi e non invia nulla al server.

## Comportamento

- Aggiunge all'elenco specificato dal PRIMO argomento, indipendentemente dall'elenco attualmente selezionato. Le coppie numericamente identiche ripetute non vengono duplicate.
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

### Salta tutte le pile d'oro durante la ricerca a terra

```vb
SUB Main()
    UO.AddIgnoreList("loot_skip", 0x0EED)
    UO.SelectIgnoreList("loot_skip")
    # Cerchiamo eventuali type rimanenti e non oro specifico.
    VAR item = UO.FindType(-1, -1, "ground")
    IF item = "" THEN
        UO.Print("No unignored ground object found")
        RETURN
    END IF
    UO.AddObject("next_loot", item)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- loot_skip è il nome del set. Lo color omesso significa qualsiasi hue. FindType restituisce hex - la stringa ID o la stringa vuota; qui il risultato viene memorizzato sotto next_loot e l'elemento non viene spostato. Cercando il terreno puoi trovare anche mobile.

### Escludere solo un colore della veste

```vb
SUB Main()
    # 0x1F03 - graphic vesti; 0x0044 è un esempio di colore protetto. Robu consente un'altra ricerca hue. Questa è protezione dalla selezione tramite filtraggio della ricerca, non dallo MoveItem diretto rispetto al noto ID.
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044)
    UO.SelectIgnoreList("keep_colored")
    VAR robe = UO.FindType(0x1F03, -1, "backpack")
    IF robe <> "" THEN
        UO.AddObject("candidate_robe", robe)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x1F03 - graphic vesti; 0x0044 è un esempio di colore protetto. Robu consente un'altra ricerca hue. Questa è protezione dalla selezione tramite filtraggio della ricerca, non dallo MoveItem diretto rispetto al noto ID.

### Crea due set indipendenti e includine uno

```vb
SUB Main()
    UO.AddIgnoreList("skip_gold", 0x0EED)
    UO.AddIgnoreList("skip_robes", 0x1F03)
    UO.SelectIgnoreList("skip_gold")
    # Per ora è escluso solo l’oro. Questa non è un'unione di due elenchi.
    UO.SelectIgnoreList("skip_robes")
    # Le vesti sono ora escluse; il filtro oro non è più attivo.
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Le regole vengono memorizzate in entrambi gli elenchi. Per escludere sia l'oro che le vesti allo stesso tempo, aggiungi entrambi gli type a un elenco.

---

[ru](API-UO-AddIgnoreList) · [en](API-UO-AddIgnoreList-en) · [uk](API-UO-AddIgnoreList-uk) · [de](API-UO-AddIgnoreList-de) · [fr](API-UO-AddIgnoreList-fr) · [it](API-UO-AddIgnoreList-it) · [es](API-UO-AddIgnoreList-es) · [zh-tw](API-UO-AddIgnoreList-zh-tw) · [ja](API-UO-AddIgnoreList-ja) · [ko](API-UO-AddIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
